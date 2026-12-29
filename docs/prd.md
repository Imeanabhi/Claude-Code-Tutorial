# PRD: Meeting Follow-Up Reminders

## 1. Problem Statement

Product managers who run five or more meetings a week leave each one with action items, but nobody tracks them afterwards. Teams often find out a week later that nothing happened, which causes slipped deadlines, repeated meetings and awkward chasing.

It matters now because the number of open items grows with every meeting, and PMs are the default person to chase them. `[ASSUMPTION]` Existing task tools don't solve this because copying items into them takes too much effort after a meeting.

## 2. Goals

All targets are starting points to confirm. `[ASSUMPTION]`

- Increase action items completed by their due date from a measured baseline to 70% within 60 days of launch. `[NEEDS INPUT: baseline]`
- Increase action items with a named owner and due date to 90% within 30 days.
- Reduce time PMs spend chasing follow-ups by 50% within 60 days.
- Reach 40% of PMs using it for a second meeting within 14 days of their first.

## 3. Non-Goals

Version 1 will not:

- Record, transcribe or join meetings
- Require accounts, logins or passwords
- Replace project tools such as Jira or Asana, or sync with them
- Send Slack, Teams or text message reminders
- Offer a mobile app
- Report on individual or team performance

## 4. Users & Use Cases

**Primary user:** a PM running 5+ meetings a week.
**Secondary user:** an action item owner, who receives reminders and may never visit the main site.

**Scenario 1: Straight after a meeting.** Priya finishes a launch review with a page of rough notes and three minutes before the next call. Priya pastes the notes in, sees four suggested action items, corrects one owner, adds email addresses and confirms. Reminders are scheduled before the next call starts.

**Scenario 2: The owner gets a nudge.** Sam agreed to send pricing data by Thursday. On Wednesday morning, Sam gets an email naming the task, the meeting and the due date. Sam clicks "Mark done" without signing in.

**Scenario 3: Preparing for the next meeting.** Before the weekly sync, Priya opens the private link for last week's meeting, sees two items done and one overdue, and spends the meeting on the overdue one.

## 5. User Stories

**Must-have**

1. As a PM, I want to paste meeting notes and get suggested action items so that I don't have to retype them.
2. As a PM, I want to edit and confirm each item's task, owner and due date so that reminders are accurate.
3. As an action item owner, I want an email reminder before the due date so that I don't forget.
4. As an action item owner, I want to mark an item done from the email so that I don't need an account.
5. As a PM, I want a private link showing each item's status so that I know what to follow up on.

**Should-have**

- As a PM, I want an alert when an item is overdue so that I can step in early.
- As an owner, I want to stop reminders so that I control what I receive. `[NEEDS INPUT: may be a must-have for legal reasons]`

**Nice-to-have**

- As an owner, I want to suggest a new due date so that the PM knows my real timeline.
- As a PM, I want to copy a status summary so that I can paste it into an agenda.

## 6. Acceptance Criteria

**Story 1: Suggest action items**

- **Given** a PM has pasted notes containing action items, **when** they select "Find action items", **then** they see a list with a task and any owner or due date found in the notes.
- **Given** the notes contain no clear action items, **when** the check finishes, **then** the PM sees a message saying so and can add items by hand.
- **Given** an owner or date isn't in the notes, **when** the list appears, **then** that field is blank and highlighted, not guessed.

**Story 2: Edit and confirm**

- **Given** an item is missing a task, owner email or due date, **when** the PM tries to confirm, **then** the missing field is flagged and nothing is scheduled.
- **Given** all items are complete, **when** the PM confirms, **then** reminders are scheduled and a private status link is shown.

**Story 3: Email reminder**

- **Given** an open item is due tomorrow, **when** it reaches 9:00 am in the PM's time zone, **then** the owner gets one email with the task, meeting name, due date and a "Mark done" button. `[ASSUMPTION: timing]`
- **Given** an item is already done, **when** its reminder time arrives, **then** no email is sent.
- **Given** an item is confirmed after its reminder time has passed, **when** it is saved, **then** the reminder is sent immediately.

**Story 4: Mark done without a login**

- **Given** an owner clicks "Mark done" in the email, **when** the page opens and they confirm, **then** the item shows as done on the PM's status page.
- **Given** an email security scanner opens the link automatically, **when** nobody confirms on the page, **then** the item stays open.

**Story 5: Private status link**

- **Given** a PM opens their status link, **when** the page loads, **then** each item shows as open, done or overdue, with its owner and due date.
- **Given** someone enters an invalid link, **when** the page loads, **then** no meeting information is shown.

## 7. Risks & Assumptions

| Risks | Assumptions |
|---|---|
| Without logins, anyone who has a private link can see that meeting's items | PMs will accept private links in place of accounts `[ASSUMPTION]` |
| Reminder emails may land in spam | Email is the right channel for owners `[ASSUMPTION]` |
| Suggested items may be wrong or incomplete, so the PM must review them | PMs already take some form of written notes `[ASSUMPTION]` |
| The tool could be misused to email strangers, so it needs sending limits | One reminder is enough to change behavior `[ASSUMPTION]` |
| A lost link can't be recovered through an account | PMs know or can find owners' email addresses `[ASSUMPTION]` |
| Two weeks is tight; delays with email setup could push launch | An outside email service and AI service can be used `[ASSUMPTION]` |

## 8. Open Questions

Owners are suggestions. `[NEEDS INPUT]`

- Can meeting notes be sent to an outside AI service? (Legal/Security)
- How long do we keep notes and email addresses, and how can someone have theirs deleted? (Legal)
- Do reminder emails need an unsubscribe option at launch? (Legal)
- Should we email PMs their private link so they can't lose it? (PM)
- Should owners see the whole meeting's items or only their own? (PM/Design)
- What is the monthly budget for email and AI costs? (PM)
- What do we cut first if the two weeks run short? (PM/Engineering)

## 9. Success Metrics

**Leading indicators (first 2 weeks)**

- Share of PMs who paste notes and go on to confirm at least one item
- Median time from pasting notes to scheduling reminders (target: under 3 minutes) `[ASSUMPTION]`
- Share of suggested items confirmed without edits
- Share of reminder emails delivered successfully

**Lagging indicators (30–60 days)**

- Share of action items completed by their due date
- Share of PMs still using it weekly after 30 days
- PM-reported time spent chasing follow-ups, from a short survey before and after

---

Review the [ASSUMPTION] and [NEEDS INPUT] sections before sharing with engineering.
