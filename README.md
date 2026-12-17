# Habit Planner

[![CI](https://github.com/alex-elivate/habit-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/alex-elivate/habit-planner/actions/workflows/ci.yml)

An Apple habit app built around morning and evening routines, following the framework in James Clear's *Atomic Habits*.

A reminder starts the routine. The app shows one habit at a time. You mark it complete and the next one appears. You can add a new habit only once the previous one has bedded in.

Most habit apps show a checklist and let you pick items in any order. That works against the point of a routine, where the sequence is what makes the behavior automatic. Sequencing is the product here.

## Status

Phases 3 to 7 are built: the iOS app, the watchOS app and its bridge, the widgets and
complications, Siri and Shortcuts, and the Mac app, with 260 package tests. The iPhone app and
the Mac app run from development builds on real devices. Sync between them works in the
development environment, Siri works on both, and medication links work on the phone. The watch
app has run on simulators only: Xcode 27 has not yet discovered a real watch to register it.
The CloudKit schema has not been promoted, so there is no TestFlight build yet. See
[Before the first TestFlight build](#before-the-first-testflight-build).

## Platforms

All Apple. iPhone, Apple Watch, and Mac. A web dashboard was considered and dropped in favor of a native Mac app, which covers the same reporting need and avoids reading Apple's private CloudKit schema from outside.

## Architecture

```
HabitKit          pure Swift. Domain model, scoring, rules. No SwiftData, no UI.
HabitStore        SwiftData models, mapping, container config. Depends on HabitKit.
HabitIntents      App Intents, shared across every platform.
HabitAI           macOS only. On-device model access behind a protocol.
```

`HabitKit` knows nothing about `HabitStore`. The arrow points one way, which is what keeps the
domain testable with no container and preserves the exit path if SwiftData and CloudKit turn
out not to work together for this app.

Target topology is three app targets: iPhone, watch and Mac. The plan was one multiplatform target for iPhone and Mac. Phase 7 chose a separate Mac target instead, so the iPhone code needs no `#if` around UIKit, HealthKit, the watch bridge and notifications, and the Mac gets a sidebar layout rather than iPhone screens. watchOS cannot join a multiplatform target in any case.

The apps share code by folder rather than by target: `AppCore` (the model), `SharedViews` (the editor and routine list), `Shared`, `Intents` and `WidgetShared`. The one view modifier that differs, the inline title, is defined once in each app.

### Where data lives

| Device | Store | CloudKit |
|---|---|---|
| iPhone | SwiftData | Full peer |
| Mac | SwiftData | Full peer |
| Watch | SwiftData | Local only |
| Widgets | Shared App Group | Read only |

**The watch never talks to CloudKit.** Apple has an acknowledged bug (FB17685611) where SwiftData with CloudKit sync terminates the watch app 30 to 60 seconds into an extended runtime session when the iPhone is disconnected. That is the exact condition this app needs to work in, since the whole point is running a routine with your phone in another room. There is also a documented history of watch CloudKit sync degrading to hours, or working only while the watch is charging, because sync is scheduled by a system daemon with no override available to apps.

So the watch keeps a local store and bridges to the phone over WatchConnectivity. See [The watch](#the-watch). Only the iPhone and Mac write to CloudKit.

### Nothing derived is stored

There is no streak count, no `isLockedIn` flag, and no completion tally in the data model. Completions are append-only immutable events, and every score and rule decision is computed by folding that log at read time.

Lifecycle works the same way. Pausing and archiving are events in their own log rather than fields on the habit. A single mutable `pausedOn` cannot describe a pause that ended, so resuming would either replay the paused days as misses or freeze the habit forever. A log handles any number of pauses and survives last-writer-wins replication, because nothing is ever overwritten.

This is a direct consequence of the sync design. CloudKit replicates last-writer-wins, offers no unique constraints, and does not guarantee that related changes save atomically. A gate that makes an irreversible decision from stored aggregate state would misfire on that foundation, and it would misfire quietly.

The same reasoning drives event identity. A `CompletionEvent` derives its ID from its content, specifically `(habitID, dayKey, slotIndex)`, so the same completion arriving by two different sync paths collapses into one record instead of double-counting the day. Equality and hashing delegate to that ID, so a `Set` cannot disagree with it.

Completions are correctable, which matters because HealthKit can propose one and get it wrong. Undoing a tick appends a retraction rather than mutating or deleting anything, and the fold takes whichever assertion was recorded last.

That needs two clocks. `occurredAt` is when the habit was done, `recordedAt` is when somebody said so, and they come apart whenever a completion is backfilled from Health a day later. Conflicts resolve on `recordedAt`, so a correction wins. The surviving `occurredAt` is the earliest asserted, so a completion arriving twice keeps the moment it actually happened.

Because nothing derived is stored, a retraction needs no repair. The gate simply recomputes. If it had already opened and a habit was added, that habit stays and the gate closes again behind it.

## Domain rules

### Lock-in gate

A habit unlocks the right to add another when, across the trailing 28 **scheduled occurrences**:

- completion rate is at least 85 percent, and
- no two consecutive misses fall within the last 14 days

Counting occurrences rather than calendar days means a three-times-a-week habit is judged on the same terms as a daily one. Left to run, this lands somewhere in the four to ten week range.

That range is the point. Clear deliberately avoids naming a number of days. The study he cites, Lally et al. (2010), found a mean near 66 days across a range of 18 to 254. The familiar 21-day figure traces back to Maxwell Maltz's observations of plastic surgery patients and describes nothing about habits.

#### How progress is shown

The bar under a locked routine counts sessions done against the 24 of 28 that bedding in
needs, so a habit done every day pulls ahead of one done twice. The text reads, for example,
"Done on 5 of 6 sessions so far. Beds in at 24 of 28." It says when a habit has missed more
than 28 sessions allow, since it then needs longer, and it shows a double miss as soon as there
is one rather than only once the 28 sessions are up. An earlier version counted sessions
elapsed instead, so every habit that joined on the same day showed the same bar.

#### Falling behind

A habit the routine is waiting on is falling behind when it can no longer bed in by its 28th
session, or two misses in a row will still be holding it when it gets there. Waiting longer
will not fix either of those by itself. A double miss early on does not count, since it stops
counting after 14 days, before a daily habit reaches 28 sessions. `LockInGate.isBehind`
projects the 28th session on the habit's schedule, and checks the pair against the day after
it, when the gate judges that session. It uses the latest pair in the window, which is the one
that counts longest. Today then links to the habit, and its page offers three changes from the habit method,
each opening the editor on the field to change:

- **Make it smaller**, with a two-minute version.
- **Tie it to a cue**, something that already happens in the routine.
- **Change its days**, to the days that can be kept. A change that would open the routine early
  is still refused.

Once the habit has been done three sessions in a row, the help goes away, and it comes back
with the next miss. Behind can stay true for weeks after a recovery, until the misses leave the
window, and offering ideas all that time nagged about a habit that was going fine. Today counts
toward the three once it is done. `LockInGate.needsHelp` decides this from the same history,
with nothing stored. The lock-in line still says when a habit needs more than 28 sessions.

Moving the habit to the other routine is not offered. A habit that changes routine would need
its own join day for the gate, which is a new stored record, so it is left for later.

#### The starting set

Somebody who already has a routine should not have to enter it one habit every four weeks. On a
routine's first day, any number of habits can join. That day is worked out from start days
alone, so nothing records that setup happened. A routine is in setup while it has never had a
habit, or every habit it has ever had started today, and the window closes at midnight.
Archived habits count, so archiving a whole routine does not reopen it. Neither does winding
the clock back: anything recorded after "today" means today is not the day it claims to be.

The gate judges the newest **cohort**, every habit that joined on the latest join day, and
waits on whichever is furthest from bedding in. A cohort is normally one habit. After setup it
is the whole starting set, so the routine opens only once every starting habit has bedded in.
Habits somebody already does pass in about four weeks, and a starting set too large to keep up
shows up as the reason the routine stays shut. Two devices that each add a habit on the same
day, before either sees the other's, also form a cohort, and both are judged.

The app opens on a setup screen for each routine when nothing is stored. It says to skip it on a
second device, and closes itself if habits arrive from iCloud before anything is typed. If they
arrive after, it adds nothing, since the routine is no longer in setup.

#### After the starting set

Only the habit that most recently joined the routine is judged. Three rules keep that from being
sidestepped:

- **A paused habit still holds the gate.** Otherwise the person could pause the newest habit, add
  another, and resume, leaving two bedding in at once. Archiving is what releases it.
- **Restoring from the archive works like adding.** It is allowed when the gate is open or the
  habit had already bedded in. A restored habit that had not bedded in rejoins the routine on
  the day it comes back, and is judged next. One that had bedded in takes its old place back,
  so it cannot stand in for a newer habit that is still bedding in.
- **A schedule change may not open a shut gate.** Nothing derived is stored, so changing a daily
  habit to three days a week re-judges every past day, and missed off-days stop counting as
  misses. That is allowed except where it would unlock the routine early.

### Never miss twice

One miss costs you the day but leaves the streak standing. Two consecutive misses end it. After a single miss the app enters a visible recovery state, because the second miss is where habits actually die.

A consequence worth knowing: alternating completion and miss keeps a streak alive indefinitely. That is intended. The streak is there to motivate, and the 85 percent gate is what actually judges consistency. Making the streak do both jobs would do both badly.

### Days are resolved once

A `DayKey` is a civil date stored as its `yyyyMMdd` integer. It is resolved in the user's time zone at the moment of completion and then stored, never recomputed from a raw `Date` later. Without this, flying east would silently add or remove a day of streak and misfire the gate.

Arithmetic on a `DayKey` is time zone free and uses integer math rather than `Calendar`, because folding a year of history per habit runs on every widget refresh. A test walks four years day by day and checks every year, month, day, and weekday against Foundation, so the hand-rolled version stays pinned to the real calendar.

### Outside signals propose, they never own

HealthKit can suggest that a walk happened or that a dose was logged, and the app still writes and owns the completion. Deriving completion from a live query would rest the gate on data that can vanish: revoking read permission returns an empty result set that is indistinguishable from never having done the habit, with no API to tell the two apart. Samples are also user-deletable, authorization is granted per medication, and iOS 26 lets someone share only a recent window of history.

The app does count today's habit when Health shows it, but only as a proposal that fills a blank: it writes through `propose`, never over something the person recorded, and it offers an undo. See [Apple Health](#apple-health).

So a health-backed habit degrades to an ordinary checkbox when the signal is missing, and the history already recorded is untouched. The drug, the dose and the schedule stay in Apple Health, which owns them properly.

### An unfinished day is not a miss

Today is held apart from settled history. A habit due today that has not been done yet is unfinished. Counting it as missed would break every streak each morning before breakfast.

## Persistence

`HabitStore` holds the SwiftData models and the mapping between them and HabitKit's value
types. Nothing above it ever sees a `@Model` object. Reads return domain values, which are
`Sendable`, so a model object cannot escape the actor that owns its context.

### Two stores, and only one of them syncs

The synced store holds habits, completions, lifecycle events and routine runs, and replicates
to the private CloudKit database. A second store holds one model and never leaves the device.

That second store exists for App Store guideline 5.1.3(ii), which says an app may not store
personal health information in iCloud. The only thing in it is the per-habit binding that says
what to ask HealthKit about, and for a medication habit that names a drug the person takes.

It is the only thing kept, because everything else a reconciliation might want turns out to be
derivable. A ledger of already-consumed health samples is unnecessary, since completion
identifiers are content-addressed and re-reading the same day produces the identifier that is
already there. Dose status and sample durations are unnecessary, since the app owns "done or
not done" and measures its own durations from its routine runs. A binding is also per-device
in practice, because HealthKit authorization is per-device and macOS has no HealthKit at all.

A completion the app writes after a health signal proposed it stays in the synced store. It is
the app's own record of a confirmation rather than a copy of a health sample, and that is the
line the split is drawn on.

Nothing in the framework enforces that split. An earlier version of this section claimed
SwiftData refuses to let one model type appear in two configurations. It does not. A container
built that way is accepted, and a record saved through it persists without complaint.

So the boundary is these two arrays and the tests behind them. Moving a model between them is
an App Store decision rather than a refactor, and the test that guards it has to be the kind
that would actually notice. Asserting `cloudKitContainerIdentifier == nil` does not: that
property reads `nil` for a store that does not sync and for one that syncs automatically, so
the obvious assertion stays green while the drug identifier replicates to iCloud.

### Deduplication without unique constraints

CloudKit has no unique constraints, and SwiftData rejects `@Attribute(.unique)` on a synced
model. Nothing in the storage layer can stop the same completion existing twice.

The defence runs in two places and both are needed. On write, the store collapses whatever
already carries the same content-addressed identifier. On read, the fold runs the domain's own
resolution over whatever it finds, because a write today cannot stop a peer's row arriving
tomorrow.

Both call into HabitKit rather than reimplementing the rule. Two copies of a subtle precedence
rule that have to agree forever will stop agreeing.

The rule itself has to survive being applied one record at a time. A store does not fold a set,
it folds the incoming assertion into the single row it already holds, so folding incrementally
has to give the same answer as folding everything at once. That is why the survivor is a merge
of two pairs rather than a choice between records. Status, source and `recordedAt` describe the
assertion and come from the one made last. `occurredAt` and the time zone describe the doing and
come from the earliest asserted.

Returning the earliest record whole is the obvious shortcut and it is wrong, because it carries
that record's `recordedAt` along with its `occurredAt` and winds the survivor's clock backwards.
In memory nobody notices, since nothing reads `recordedAt` after a fold. A store notices: it
resolves the next conflict against the result, so a stale retraction beats a newer completion
and the day flips to not done. Two devices receiving the same records in a different order
reached different answers and then fought over the row.

### Habits and their events are not related records

They are joined by a plain identifier instead. CloudKit does not guarantee that related
changes save atomically, so a completion can arrive before the habit it belongs to. As a flat
record that is merely early. As a relationship it would be an orphan.

A routine run and its steps are the exception and do use a relationship, because they are
written together in one save on one device and a step means nothing without its run.

### Every completion says who asserted it

A record carries whether the person ticked it or a signal proposed it. `Habit.completionSource`
cannot answer that question, because it is a mutable expectation about the habit rather than a
fact about the record, so flipping a habit to automatic would retroactively relabel every
completion ticked by hand.

The field is here now because a column added after the schema freezes leaves every record
written before it permanently unattributable. Nothing scores it, and the lock-in gate may never
read it.

### An outside signal may only fill a blank

A bounded reconciliation on launch re-reads a trailing window of HealthKit, so it repeatedly
meets days that already have an answer. It is allowed to write only where nothing has been
asserted at all.

Guarding on "no assertion" rather than "no completion" is the whole point. A retraction is an
assertion, and it is exactly the one that must survive. Without that rule a backfill arrives
with a fresh timestamp, beats the retraction on recency, and a habit the person deliberately
un-ticked ticks itself again every morning with no way to stop it.

### The watch downgrade lives in the factory

A request to sync is downgraded to a local store on watchOS by the container factory, so no
call site can opt out of it by accident. The platform is a parameter rather than a compilation
condition, which means the rule is exercised by the test suite on every run instead of only in
a build nobody runs tests against.

### The schema freezes on promotion

SwiftData has no `initializeCloudKitSchema()`. That call belongs to
`NSPersistentCloudKitContainer`, and the instruction does not carry over however often it is
repeated. SwiftData creates record types and fields lazily in the development environment as
records are saved, which has a consequence worth stating plainly.

A field exists in the schema only once a record carrying a non-nil value for it has been saved.
An optional the development build never populates is simply absent, and promoting in that state
makes it permanently absent from production, because a promoted schema accepts additions but
never renames or removals.

So `primeCloudKitSchema()` writes one record of every synced type with every field populated,
then deletes them. The deletions sync. The schema they created does not go away. Run it once
from a development build, confirm every type and field in the CloudKit dashboard, and only then
promote.

Guarding that is harder than it looks. The first attempt read its own source file and checked
that eight field names appeared somewhere in it, which passed when a field was genuinely
missing. Reflection is no help either, because a model's stored values live in its backing data
and `Mirror` reports them as absent whatever they were set to. What works is deriving the list
of optional columns from SwiftData's own schema at runtime and comparing it to an explicit
expected list. Adding an optional to a synced model then fails that comparison immediately,
which forces whoever added it to go and populate it.

Every model also carries a `schemaVersion` and a spare `payloadJSON`, because the cheapest time
to add an escape hatch is before the thing it protects is immutable.

## The app

`App/HabitPlanner.xcodeproj` holds the iOS target and its UI tests. The project uses
folder-synchronized groups, so adding a Swift file under `App/HabitPlanner/` needs no project
edit. Identifiers live in one place, `AppIdentifiers.swift`.

### The Today screen

On the iPhone and the Mac, every habit is done from the list. There is no separate runner
screen. The watch keeps its one-habit runner, since a list you swipe through is harder to use
on a screen that small.

- **Swipe right to do a habit.** Any habit due today can be done, in any order.
- **Swipe left to skip it.** Skip records nothing about the habit, so once the day settles it
  reads as a miss. Until then a skipped habit can still be done with a swipe right.
- **Swipe a done habit left for Not done**, which retracts the completion. Swipe a skipped
  habit left for **Unskip**. Both put the habit back where it was.
- **Tap a habit** to open its details. On the Mac, right-click offers the same actions.
- **Starts when.** Each routine opens with the cue that starts it, which is the first active
  habit's cue, since in a stack every later habit's cue is the habit before it. It has no
  swipe, no done state and is not counted, so it is drawn as a lead-in rather than as a habit.
  Tapping it opens that habit's editor on the cue, and with no cue it reads **Add a trigger**.
  Nothing is stored for it: reorder the routine and it follows the new first habit. The first
  habit's own row stops repeating the cue.
- **Undo.** After every swipe, a bar along the bottom says what happened, with **Undo**, for
  five seconds from when it shows, or twelve with VoiceOver. Undoing the completion of a habit that had been
  skipped leaves it skipped again, and undoing Not done on a habit counted from Health puts
  back Health's time. An offer applies only while the habit is still on the same day and in
  the state the swipe left it, so a change from elsewhere or midnight withdraws it. The offer
  lives in memory only.

The next habit in sequence has a ring round its icon. It is the one the widget's Done button
and Siri tick, because the list, the widget and Siri all plan from the same `RoutineRunner`
resuming today's run. `RoutineRunner.states` folds where each habit stands: done, skipped,
next, waiting, or not due.

Whether a habit was done or skipped is not stored on the run. The completion log says what was
done, and a step the run passed without a completion was skipped. A second copy would be one
more thing that could disagree after a correction.

A swipe lands on the day the list was folded for, so a swipe in the minutes after midnight and
before the next reload still counts for the day on screen. A habit done out of order still
leaves a step on the run, with no duration.

Each time the app opens or comes back to the screen, it asks Health whether any linked habit
due today has already happened. If it has, the app counts it at the time Health shows, and the
undo bar says so, "Counted from Health: Meds", for at least eight seconds from when Today
shows it, so a count made while another screen was up is not lost. This only fills a blank. A
habit somebody has already marked done or not done today is left alone, and so is one whose
count they undid, since the undo writes a retraction and `propose` refuses any day that
carries an assertion. A skipped habit can still be counted, because a skip records nothing
about the habit.

When one medication is linked in both routines, a dose before noon counts for the morning habit
and a dose from noon on for the evening one, so one dose never ticks both. An evening medication
habit takes only doses from noon on even when the drug is linked nowhere else, so a twice-daily
drug's morning dose does not tick it. The past-day backfill follows the same rule. See
`HealthMatching`. The limit of splitting on the clock is a morning dose taken after 12:00,
which counts for the evening. Two habits in the same routine linked to the same medication would
both count one dose, which no routine needs.

One known limit: a Not done marked on another device that has not yet synced cannot be seen
here, so a count from Health made in that window wins, being the later assertion. Undo, or Not
done again, puts it right.

If a habit was not counted, for example after an undo, the row still shows Health's time,
and a full swipe right counts it at that time.

A reminder, a widget tap, the Mac's Routine menu and "Start my morning routine in Habit Planner"
open the app on Today at that routine.

### Habit icons

Each habit has an icon and a colour, chosen in the habit's editor from a fixed set. Both are
stored on the habit and sync, because they are the person's choice and nothing else could say
which picture they wanted. They are the only cosmetic fields in the schema.

Until the person picks, the icon is suggested from words in the title, such as "water" or
"read", or from the routine when nothing matches. The suggestion is worked out each time and
never stored, so renaming a habit updates it. A stored icon or colour that this build does not
recognise, written by a newer build, shows the suggestion instead. It does not make the habit
unreadable.

### Reminders

Reminders are planned per day from each habit's schedule, 14 days ahead, and replanned every
time the app opens or its habits change, including changes synced from the Mac or watch and
habits counted from Health. A day with nothing due gets no reminder, and today's drops out as
soon as the routine is finished. Reminder times are a per-device preference and live in
`UserDefaults`, not in the synced schema.

Each reminder names one habit and has **Done** and **Skip** buttons that act on it from the
lock screen, without opening the app. Today's names the habit next now, and later days name the
first one due. After either button, a silent follow-up names the next habit with the same
buttons, so a whole routine can be worked through from the lock screen. It does not repeat
what was pressed. After the last habit nothing follows, and the earlier follow-up is cleared. A button acts only on the habit its reminder names. If that habit was
done or skipped somewhere else meanwhile, nothing is written and the follow-up says so, since
acting on whichever habit is next would mark done something nobody did. After every reload,
delivered reminders whose habit has been passed, or whose day is over, are taken back. A
reminder from an earlier day changes nothing and says so.

The app runs in the background for this and holds its background time until iCloud has the
write, as it does for the widget. The delegate uses the completion-handler form of
`didReceive`, called on the main thread. The `async` form returns on a background thread, and
UIKit stopped the app with an assertion when it was in the background.
`ReminderActionTests` found that by pressing Done on a real reminder. The watch does not act on
the buttons yet. It registers the same category with no actions, so a forwarded reminder shows
no buttons there and a tap opens the watch runner.

### Apple Health

A habit can be linked to a workout type or to one medication. When that habit is next on the
Today screen, the app queries Health in the foreground and offers to count it. The person
confirms.
On launch, a backfill proposes completions for settled days the app was never opened, capped at
seven days and never earlier than the day the link was made. It goes through `propose`, so a
day somebody un-ticked stays un-ticked.

The link itself, which for a medication names a drug, is stored only in the local health store.

#### Linking a medication

Health shares medications one at a time, and it asks which ones only the first time the app
requests them. A medication left out then does not appear in the app's list until it is shared
from Health. To link your medications:

1. Add each medication in the Health app, under Medications.
2. In Habit Planner, open a habit, tap **Link to Apple Health**, then **Choose medications**.
   Health asks which medications to share. Turn on every one you want to link, not only the one
   for this habit.
3. Pick this habit's medication from the list.
4. For a medication you did not share the first time, tap **Share another medication**, or open
   Health, tap your profile picture, then **Apps**, then **Habit Planner**, and turn it on. Come
   back to Habit Planner and it appears in the list.

A dose counts only when it is logged as taken in Health. A link from a build before September
2026 says "Relink needed" and counts nothing until you unlink it and link it again.

### Exporting your data

Settings has **Export your data**, under Your data. It shares two files, named for the day:

- **Habit Planner YYYY-MM-DD.json** holds every record the store has: habits, completions and
  their retractions, pauses and archives, routine runs and planned habits. It holds records,
  never scores or streaks, since those are folds a later version can work out again. Lists
  are sorted by day and habit, so two exports can be compared line by line.
- **Habit Planner YYYY-MM-DD completions.csv** has one row per day a habit was marked, for a
  spreadsheet: date, routine, habit, Done or Not done, whether you or Health recorded it, and
  the time it was done where you were.

Health links are left out. Each is a setting on one device, and a medication's identifier
means nothing on another. Records the store could not read are listed in the JSON by
description, so an export that is missing something says so. On the Mac, **File > Export
Your Data** saves both files in one folder. Nothing reads an export back yet. `HabitExport`
in HabitKit carries a `format` number for when something does.

## The watch

`App/HabitPlannerWatch/` is a watchOS app embedded in the iOS app. It runs routines and nothing
else. Habits are added, edited and gated on the phone.

### A replica, not a summary

The watch holds every record the phone holds, apart from Health bindings, and folds them with
the same HabitKit code. The alternative was for the phone to send a computed score and streak,
which is derived state computed on another device at another moment. The watch would show it
confidently long after it stopped being true.

### Two files, one in each direction

The phone sends a `WatchSnapshot` with every habit, completion, lifecycle event and recent run.
The watch sends a `WatchReport` with every completion and run from a window of recent days.
Both travel by `transferFile`, which queues and waits out the phone being in another room.

The plan had been `updateApplicationContext` and `transferUserInfo`. Both have undocumented
size limits, and a snapshot of every completion outgrows them within a year of daily use.
Files have no such limit. Each side cancels any transfer still waiting before it queues the
next, because the new file contains everything the old one did.

### Merging, never replacing

Neither side ever swaps its store for what arrives. It merges, through the same rules CloudKit
delivery already goes through: completions fold on `recordedAt`, lifecycle keeps the later
decision. So a snapshot built before the phone heard about a tick on the watch cannot erase
that tick, and a tick the phone has since undone arrives back as undone.

Runs merge by `RoutineRun.merged(with:)`, which keeps the earliest start, the latest end and
the latest reopen of every step. A late copy with a step still open can therefore never reopen
one the other device closed. An Unskip, a Not done, or Back on the watch is recorded as a
reopen time rather than by clearing the end, so it survives the merge as well: a step counts as
passed only when it ended after it was last reopened. The store's own writes merge a step the
same way, so a device that has not yet heard of a reopen through iCloud cannot undo it by
writing its older copy.

Merging something the store already knows writes nothing. On the phone every rewritten row is a
CloudKit upload, and a report arrives after every step of a watch routine.

### Nothing the watch writes is lost on the way

The watch writes its store first and builds the report from it afterwards. The window reaches
back to yesterday, to every day with a report still waiting, and to the earliest write the
phone has not yet confirmed receiving. That last one covers the app being killed between a tick
and its report.

On the phone, a report is moved into an inbox on disk before it is read, and deleted only once
merged. One from a newer watch app waits there until the phone updates. One that can never be
read is moved aside rather than deleted.

### Demo data never crosses

Neither app activates the bridge in the in-memory debug mode. Demo habits sent to a watch would
sit in its replica for good, and anything sent back would reach CloudKit.

### Reminders

The watch schedules none of its own. The phone's reminder is forwarded to the wrist when the
phone is locked, and tapping it opens the watch runner on that routine. The watch is the only
device that still has a runner.

## Widgets and complications

One widget, "Routine", in every family each platform supports. The iPhone gets home screen
sizes small, medium and large, and lock screen circular, rectangular and inline. The watch gets
circular, rectangular, inline and corner complications. Each shows the routine's next habit,
today's progress, how close the newest habit is to bedding in, and the habit planned for when
it does.

### A widget folds the store, it does not read a summary

The widget extension opens the shared store read only and folds it with the same HabitKit code
the app uses, through `Glance`. The app never writes anything for a widget to read. A summary
written after each reload would be derived state, and it would be wrong in exactly the cases
that matter: a change delivered by CloudKit while the app is closed, or midnight arriving with
nobody there to rewrite it.

The widget opens the synced store only. The health store is outside the App Group on purpose,
and a widget has no use for a binding. It still has to open that store with the app's whole
model, health binding included. A store file records the hashes of the model that created it,
and opening it with the synced models alone reads as a different model. Core Data then tries a
migration, which a read-only store cannot run, so the open fails.

The timeline has three entries at most: now, noon and midnight. Those are the only moments the
answer can change without a record changing. Everything else is the app asking for a reload,
and it asks only when the fold has actually changed, because reloads requested from the
background count against a daily budget.

Morning is featured until noon and evening after it. A finished morning hands over to the
evening, and a routine with nothing due gives way to one that has something. An unfinished
morning never comes back in the evening while the evening still has work, because by then it
has been missed.

### Tapping opens the routine

A tap opens the app on the routine shown, through a `habitplanner://run/<routine>`
link that carries nothing else. The home screen sizes also have a Done button, which ticks the
current habit without opening anything. See [Siri and Shortcuts](#siri-and-shortcuts).

### The planned habit

A routine can hold one planned habit, the one it will add once its newest habit beds in. The
widget shows it as something to work towards, and adding a habit starts from it.

It is the smallest record that does the job: the routine, which is its identity, the title,
and `recordedAt` to decide between two devices that both wrote. A plan is cleared by writing
an empty title, never by deleting the row, which keeps the watch snapshot's promise that a
newer snapshot is always a superset of an older one. The lock-in gate never reads it.

### The watch store moved into the App Group

The complication runs in its own process and can only reach the watch's store through the
watch's App Group container. The same group identifier names a separate container on each
device, so nothing crosses between phone and watch this way. No Phase 4 build ever ran on a
real watch, so there was no old store to move.

## Siri and Shortcuts

Three intents, on iPhone and watch, each with phrases Siri knows without setup:

| Intent | Says | Does |
|---|---|---|
| Start Routine | "Start my morning routine in Habit Planner" | Opens the app on that routine |
| Mark Current Habit Done | "Mark my habit done in Habit Planner" | Ticks the habit next in sequence and says what follows |
| What's Next | "What's next in Habit Planner" | Says the next habit and how many are left |

Leave the routine out and What's Next answers for the routine the widgets feature. Mark Current
Habit Done uses the routine for the time of day instead, with no handover. Once the morning is
finished, the widget moves on to the evening, which is right for something that only shows. An
unqualified "mark my habit done" at 7:30 must not tick tonight's habit.

Start Routine hands the routine to the app's router, the same path a tapped reminder takes. It
does not open the widget's link, because only the iPhone app registers that URL scheme and a
watch app cannot register one.

**Say "in Habit Planner".** Siri passes a request to an app only when the phrase names the
app, and Apple requires every built-in phrase to include it. "Start my morning routine" on its
own never reaches Habit Planner, and Siri answers "we had a problem" without the app being
involved. For a shorter phrase, make a shortcut in the Shortcuts app with Habit Planner's
**Start Routine** action set to a routine, and give it the name you want to say, such as "Start
my morning routine". Siri runs a shortcut when you say its name.

With a Mac and an iPhone in the same room, both may answer the same request. Siri picks which
device responds, and the app has no part in that.

The watch's runner, left open on screen, follows a tick made elsewhere. When Siri or the widget
ticks the habit it is showing, it plans again from the store and moves on.

### Only the current habit, never one by name

No intent takes a habit as a parameter. Every one acts on the habit marked next in the list,
planned by the same `RoutineRunner` from the same fold, resuming today's run. A habit skipped in
the list stays skipped. The sequence is the product, so Shortcuts gets no way around it.

### The widget's button runs in the app

By default, a widget button's intent runs in the widget extension, and that extension only ever
reads the store. Apple documents that an intent conforming to `LiveActivityIntent` runs in the
app's process instead. The widget's Done intents conform for that routing alone, since there
is no Live Activity. So a tick from the widget goes through the app's own store, which is the
only one that syncs, and no extension ever opens a writable copy. The protocol does not exist on
watchOS, and a complication has no buttons that would need it.

Two things about that route were found on the iOS 26.5 simulator:

- **The widget cannot pass a parameter.** The extension fails to read its own App Intents
  metadata, and a routine set on the intent there arrives in the app as nil. So each routine
  has its own Done intent with no parameters, `CompleteMorningStepIntent` and
  `CompleteEveningStepIntent`, hidden from Shortcuts. Siri keeps `CompleteCurrentHabitIntent`.
- **The app launches with no scene.** Each app creates its launch object, which registers the
  intents' `RoutineActions`, in its `init`. Left as a `@State` default, SwiftUI builds an
  `@Observable` value lazily when a scene first draws, and a background launch for an intent
  never draws one.

### Intents write the way the app does

Each app registers a `RoutineActions` dependency at launch, over its own model. On the phone a
tick goes through the syncing store and the usual reload, so the list, the widgets and the watch
snapshot all follow. On the watch it goes through the same hooks as a runner tap, so the bridge
widens its next report before the write and sends it after. When the store failed to open, a
stand-in is registered instead, so Siri says so rather than the process stopping on a missing
dependency.

### Routine is its own enum here

The App Intents metadata processor reads an enum's cases from the module it is compiling, and
rejects one declared in another module at build time. `RoutineSlot` lives in HabitKit, so the
intents take a `RoutineChoice` that maps onto it one to one.

## The Mac app

A review-and-edit surface and a CloudKit peer. It runs routines, edits habits under the same
lock-in gate, and adds three reports:

- **A habit's calendar.** A month grid with each day done, missed, a rest day, paused, or today
  and not yet done, and weekly and monthly rates beside it.
- **Completion rates.** Every habit's last four weeks and three months, and its streak. Rates
  under the gate's 85 percent show in orange.
- **Lock-in.** For each routine, the habit being judged, its sessions and rate, and what the
  routine plans to add next.

`HabitReport` in HabitKit computes all of it from `HabitHistory` and nothing else. A day counts
in a rate exactly when it is one of the settled occurrences the gate judges, and a test holds
the calendar's done and missed days equal to those occurrences. So a report cannot disagree
with the streak, the score or the gate.

There is no Health on the Mac, since macOS has no Health data, and no reminders, since the
phone's already reach the person. CloudKit.framework is linked explicitly. A Mac target that
leaves it out syncs in Debug and silently not in Release.

The Mac widgets are the same Routine widget in the system sizes. They have no Done button,
because the protocol that runs a widget's intent in the app is iPhone only.

## Getting started

```bash
cd HabitKit
swift test
```

That runs both package targets. The package has no dependencies and the suite runs in milliseconds. That speed is deliberate. It is what keeps open the option of dropping SwiftData later if the CloudKit pairing proves unworkable.

To run the app with sample data and no iCloud, enable the `-InMemoryStore` and `-SeedDemoData`
arguments in the scheme (debug builds only). The UI tests use the same arguments:

```bash
cd App
xcodebuild test -project HabitPlanner.xcodeproj -scheme HabitPlanner -destination 'platform=iOS Simulator,name=iPhone 17'
```

CI skips `ReminderActionTests`, which presses Done on a reminder from the lock screen. CI's
simulator runs SpringBoard too slowly for it to pass reliably, so run the suite locally before
merging. Uninstall the app from the simulator first, so the notification prompt appears.

The watch app has its own scheme and UI tests, which run on any watch simulator:

```bash
xcodebuild test -project HabitPlanner.xcodeproj -scheme HabitPlannerWatch -destination 'platform=watchOS Simulator,name=Apple Watch Ultra 3 (49mm)'
```

`-LocalStore` (debug only) opens a persistent phone store that does not sync but does bridge
to the watch, for when an unsigned build cannot open the syncing one. It is only useful on
devices, for the reason in step 8 below. Widgets never see it, since it sits outside the App
Group.

The Mac app runs with the same demo arguments. `-SnapshotPages` (debug only) adds a pass that
steps through each page and saves a picture of it in the app's temporary folder, for checking
the layout without automation permissions. The Mac UI tests in `HabitPlannerMacUITests` need
someone at the machine to approve automation mode the first time.

`WidgetCheck` puts the widget on a simulator's home screen, checks what it shows and that a tap
opens the app on that routine, and keeps screenshots in the result bundle. It runs the real syncing build and
edits the home screen, so it is skipped unless asked for:

```bash
TEST_RUNNER_HABIT_WIDGET_CHECK=1 xcodebuild test -project HabitPlanner.xcodeproj -scheme HabitPlanner -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:HabitPlannerUITests/WidgetCheck
```

### Before the first TestFlight build

These steps touch the Apple Developer account and cannot be undone, so they are manual.

1. **Capabilities.** The App ID already has iCloud and App Groups. The first signed device build
   from Xcode will ask to add HealthKit and Push Notifications to it. Push is how CloudKit
   delivers changes from other devices.
2. **Prime the schema.** Run a Debug build on a device signed into iCloud. Open Settings,
   Developer, Prime CloudKit schema.
3. **Check the dashboard.** In the CloudKit console, development environment of
   `iCloud.org.trusler.habitplanner`, confirm the record types `CD_StoredHabit`,
   `CD_StoredCompletionEvent`, `CD_StoredLifecycleEvent`, `CD_StoredRoutineRun`,
   `CD_StoredRoutineStep` and `CD_StoredPlannedHabit` exist with every field. There must be no record type for the health
   binding.
4. **Promote** the schema to production. After this, fields can be added and never renamed or
   removed.
5. **Verify sync from a Release archive** on two devices. A Debug run is not evidence.
6. **Watch App ID.** The first signed build registers `org.trusler.habitplanner.watchkitapp`
   through automatic signing. It needs the App Group `group.org.trusler.habitplanner`, so the
   complication can read its store, and nothing else: no iCloud and no HealthKit.
7. **Widget App IDs.** `org.trusler.habitplanner.widgets` and
   `org.trusler.habitplanner.watchkitapp.widgets` each need the same App Group and nothing
   else. Then check on each device that the widget and the complication show your habits, not
   "Open the app".
8. **Verify the watch bridge on real hardware.** Run a routine on the watch with the phone in
   another room, then bring it back and check the ticks arrive on the phone and in iCloud.
   This cannot be done on simulators: the watchOS Simulator does not support `transferFile`,
   so both sides report a transfer delivered and the receiving app never hears of it. The
   bridge logs to the `org.trusler.habitplanner` subsystem, category `bridge`, on both
   devices.
9. **Mac signing.** The first signed Mac build needs a Mac development profile. Xcode creates one
   when signing is turned on, registering this Mac as a device. The Mac uses the same App ID
   as the phone. `org.trusler.habitplanner.widgets` needs the App Group on the Mac as well.
   Then verify sync between the phone and the Mac from a Release archive.
10. **Try Siri on both devices.** Say each phrase in the Siri and Shortcuts table on the phone
   and on the watch, and check the tick from the watch reaches the phone. The simulators ran
   the widget's Done button but not Siri.

## Roadmap

| Phase | Scope | State |
|---|---|---|
| 1 | HabitKit domain package | Done |
| 2 | SwiftData persistence and CloudKit schema | Done |
| 3 | iOS app, Today screen swipes and habit icons | Merged, awaiting device checks |
| 4 | watchOS app and sync bridge | Merged, awaiting device checks |
| 5 | Widgets and watch complication | Merged, awaiting device checks |
| 6 | App Intents, Siri, Shortcuts | Merged, awaiting device checks |
| 7 | macOS app and reporting | Built, awaiting device checks |
| 8 | Lock-in ceremony and charts | |

Deferred past v1: Foundation Models summaries (Mac only), Live Activities (iPhone-initiated only, since ActivityKit has no watchOS platform), and counting from Health in the background, while the app is closed.

### A note on Apple Intelligence

On-device AI runs on the Mac and nowhere else in this project. Apple Watch does not run Apple Intelligence on-device on any model, and its AI features require a paired capable iPhone. `SystemLanguageModel` has no watchOS availability at all.

The layer that does reach every device is App Intents, which predates Apple Intelligence and needs none of it. Voice-started routines, Shortcuts automation, interactive widgets, and the watch Action button all run on it. That is Phase 6, and it is the more valuable of the two.

## References

- Clear, James. *Atomic Habits*. Avery, 2018.
- Lally, P., van Jaarsveld, C. H. M., Potts, H. W. W., and Wardle, J. "How are habits formed: Modelling habit formation in the real world." *European Journal of Social Psychology*, 2010.
- [TN3163: Understanding CloudKit synchronization](https://developer.apple.com/documentation/technotes/tn3163-understanding-the-synchronization-of-nspersistentcloudkitcontainer)
- [Keeping a widget up to date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date)
