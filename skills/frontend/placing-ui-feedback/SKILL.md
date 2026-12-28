---
name: placing-ui-feedback
description: "Use when adding or reviewing UI feedback for an action, such as connection tests, save confirmations, copy success, refresh progress, or errors; when status text appears after a click, moves nearby controls, or disappears before it can be read. Triggers include '测试连接结果放哪里', '保存成功提示', 'button status shifts layout', and 'toast or inline error'."
metadata:
  author: QuentinHsu
  version: "2026.12.28"
---

# Placing UI Feedback

## Principle

Put an action's result near the action or in an overlay without unexpectedly moving unrelated controls. Placement depends on what the user must do with the message, not on a blanket ban on new rows. Keep a message available long enough to be read and acted on.

## Choose a place

| Feedback | Placement | Lifetime |
|---|---|---|
| In progress | In or beside the triggering control; keep its size stable | Until completion or cancellation |
| Brief local success | Beside the control, in its existing space, or as a nonblocking toast | Briefly, or until the next action if the user needs to confirm it |
| Actionable local failure | Beside the control when short; otherwise in a nearby, readable error region | Until retry, correction, or dismissal |
| Result of a page-wide or cross-page action | Nonblocking overlay or an existing global status area | According to whether the result needs follow-up |
| Persistent state or field validation | A stable status or validation area close to the relevant content | While the state or error applies |

Before adding a conditional status block, check whether showing it will push controls away just as the user is about to interact with them. Prefer a stable control label, a status slot in an existing row, or an overlay for short messages. If a longer explanation needs its own space, make that space part of the form's expected layout or show it where the user can deliberately expand it. Do not reserve a permanently empty row for a one-off success message.

## Example: connection test

Before: clicking **Test connection** inserts a new status section beneath the button, shifting **Save** downward; the success message stays there after the connection settings change.

After: the test control shows progress without changing size. A short **Connected** result appears beside it; a long failure appears in a readable error region associated with the test, with a retry path. Changing the connection settings clears the stale result. If the result region expands, it does not move the active control or hide the retry action.

## Check before shipping

- Does feedback appear in the context of the action that produced it? Can the user tell which operation failed?
- Do appearing and disappearing messages move an active target, hide an action, or cause an unexpected layout shift?
- Can long errors be read in full and acted on? Do not rely on truncation or a short-lived toast as the only error channel.
- Is the status announced accessibly without moving keyboard focus unnecessarily? Is it also understandable without color or an icon alone?
- Does the feedback clear or update when its underlying inputs or state change, rather than becoming stale?

## Boundaries

Confirmation dialogs that require a decision, persistent summaries, and explanatory form validation are not transient action feedback. They may need visible space of their own. Avoid a modal interruption for routine success or a recoverable failure.
