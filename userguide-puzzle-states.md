## Puzzle states

Every puzzle carries a lifecycle state that records how far along it is. The
state is what the dashboard groups and filters by, so keeping it current is
what makes the dashboard worth looking at.

There are six states:

| State | Meaning |
|-------|---------|
| **draft** | Being built. The grid or the fill is still incomplete |
| **filled** | Every answer is in place, but the clues are not finished |
| **finished** | Fully filled and fully clued, ready to send somewhere |
| **submitted** | Sent to a publisher and awaiting an answer |
| **published** | Accepted and printed |
| **archived** | Put aside. Out of the way but not deleted |

New puzzles start as **draft**.

### Changing the state

On the dashboard, open the dropdown in the **State** column of any row. That
opens the change-state dialog.

![change puzzle state](images/ChangeState.png)

The dialog shows the puzzle name and its current state, then lets you pick the
new one. Two extra fields appear when they are relevant:

- **Publisher** — who you sent the puzzle to, or who printed it. This is
  **required** when moving to **submitted**, and optional for **published**.
- **Date** — defaults to today. Recorded as the submission date or the
  publication date depending on which state you chose.

Click **OK** to apply. If anything is wrong, for example a missing publisher,
the dialog says so and stays open; the dropdown in the table reverts to the
old state if you cancel.

### The states are not enforced

Nothing stops you from moving a puzzle to any state at any time, in any order.
You can archive a draft, or move a published puzzle back to draft to rework
it. The states are a record you keep for your own benefit, not a workflow the
application polices. Editing is never blocked by state.

### The history is kept

Every state change is recorded permanently, along with the publisher and date,
and the current state is simply the most recent entry. Nothing is overwritten.
See [[save history and restore | userguide-save-history-and-restore]].
