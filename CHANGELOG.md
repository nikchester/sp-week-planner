# Changelog

The project is in early development (0.x). Data formats and UI may still change.

## Unreleased

- **"Move to top" in the task menu on the kanban** (right click or "⋯"): the card becomes the first one in its column,
  the order of the other cards stays. The column switches to the manual order, as after a drag and drop.
  The item is disabled for the first card and is not shown on the other pages.

## 0.14.0 — 2026-11-28

- **Kanban lists editor.** The "Kanban lists" button on the kanban page opens an editor: rename the built-in lists,
  change their order, add own lists and delete them. "Done" stays linked to task completion.
- Tasks of a deleted own list go back to "To do". Task entries keep own list ids.
- "+" of an own column puts new tasks into that column. Toasts and the "Status" item of the task menu show
  the list name, also for renamed lists.
- README is in English now, the Russian one is `README.ru.md`. Screenshots per language.

## 0.13.1 — 2026-11-12

- **A done task counts its spent time**, not its estimate: week plan, category hours, limits and the banner,
  week cards on the planning page, the week strip, the kanban "Done X of Y" and column hours.
  A done task without tracked time still counts its estimate. Open tasks count the estimate, as before.

## 0.13.0 — 2026-11-10

- **"+" in the kanban column header**, like on the Super Productivity board. It opens the usual add task bar
  of Super Productivity (`dispatchAction` with `[Layout] Show AddTaskBar`).
- Tasks created in the bar go to that column, to the kanban week and to the chosen category
  (no category chosen: unsorted). "In progress" sets the `#in-progress` tag, "Done" marks the task done.
- The plugin takes unplanned top-level tasks created after the click. The wait ends on the next click
  or key press in the plugin, or after 15 minutes. Subtasks and older tasks are not taken.
- The "Added to …" toast offers undo.
- **The task with time tracking is highlighted** on every page, like the current task in Super Productivity:
  a lighter card and a play icon in place of the checkbox (the checkbox comes back on hover).
  `plugin.js` keeps the task id from the `currentTaskChange` hook in local secret storage; the view polls it.

## 0.12.0 — 2026-11-09

- **Manual order on the kanban.** Drop a card onto another card: it goes before or after it
  (upper or lower half of the card). A line shows the place while dragging.
- The first manual move switches the column to the new sort key "Manual order (drag)". The column filter stays.
  The pencil editor offers this key only for kanban columns and can switch the column back.
- A drop on the free space of the own column moves the card to the end. A drop on the free space
  of another column only changes the status, as before.
- A card that comes to a column with manual order without a drop on a card goes to the end of it.
- The position is stored in the task entry as `o` (position) and `os` (kanban column), synced like the rest of the entry.

## 0.11.0 — 2026-11-09

- **Filter & sort for every board column.** A pencil button right of the column title opens the editor
  on the week page (per category) and on the kanban (per status). The editor is the same as for the unplanned pool.
- The filter only hides cards: hours and limits count all tasks of the column. The header shows "hidden N".
- A column without its own settings uses the common card order. "Reset" returns a column to it.
- Stored in `cfg.colViews` with keys `w:<category id>` and `k:<status>`; the settings apply to every week.

## 0.10.0 — 2026-11-09

- **Cards look like the Super Productivity board**: round checkbox box, larger title, parent task above a subtask,
  project and tags with their emoji icon or color, priority, estimate (spent / estimate), subtask count
  and due date with a calendar icon on the right. Done cards are faded. One card layout for all pages.
- **Kanban: "In progress" is linked to the `#in-progress` tag both ways.** Moving a card to "In progress" sets the tag,
  leaving the column removes it. A tag set or removed in Super Productivity moves the card on the next refresh.
  The tag is created on first use. On the first run, tasks already in "In progress" get the tag (`cfg.progressTagInit`).
- Kanban cards have a checkbox instead of the status buttons. Task menu → Status changes the column.
- No drag handle: the whole card is draggable.
- The estimate moved to the right side of the card; a click on it still opens the estimate menu.

## 0.9.0 — 2026-11-09

- **Compact week cards.** The estimate field and the "← W", "W →", "Unplan" buttons are gone from the week page cards.
  These actions are in the task menu. The "⋯" button moved to the top right corner of the card.
- The estimate in the card meta line ("estimate 1h" or "+ estimate") opens the estimate menu.
- Task menu → Week: new "One week earlier" and "One week later" items, relative to the week of the task.

## 0.8.0 — 2026-11-08

- **Ready-made filters for the unplanned pool**, shown as buttons with task counts:
  Urgent (due in 7 days or earlier, overdue included), Due in the target week, With priority,
  No estimate, Quick (≤ 30 min), Started, Old (created more than 30 days ago), From tracker.
  "My filter" is the editable custom filter. The chosen filter is remembered.
- "Filter & sort" with a ready-made filter active starts from its conditions; saving makes it "My filter".
- New date conditions: "no later than in N days" (overdue included) and "more than N days ago".
- "With priority" appears only when tasks have the `priority` field.

## 0.7.0 — 2026-11-08

- **Default limits and own week limits.** The "Categories & default limits" dialog sets the default week limit
  and default category limits. Every week uses them until you change a limit on the week page.
- The first limit change on the week page copies all current defaults into that week ("own week limits")
  and then applies the change. Later default changes do not affect such weeks.
- The week panel shows "Limits: default" or "own week limits" with a "Use defaults" button.
- A category added later uses its default limit also in weeks with own limits.
- Planning cards, the week strip, warnings and the "category limits ≤ week limit" rule use the limits of each week.
- Own week limits are stored per week under the synced key `wl_<week>`, so edits of different weeks
  do not overwrite each other during sync.

## 0.6.0 — 2026-11-08

- Category limits together cannot exceed the week limit.
  - A category limit above the free hours of the week is lowered to the free hours, with a message.
  - A week limit below the category limits together is raised to their sum, with a message.
  - The week panel shows "Allocated to categories X of Y".
  - The categories editor shows the sum while typing and blocks Save while it exceeds the week limit.
- Categories without a limit (∞) are not counted. With no week limit there is no restriction.

## 0.5.1 — 2026-11-08

- Priority looks like in Super Productivity: a digit in a ring, 1 light blue, 2 amber, 3 red.
  The light theme uses darker shades of the same colors.

## 0.5.0 — 2026-11-08

- **Task menu:** right-click any task card (or press "⋯" on it) to open a menu like the native task menu of
  Super Productivity. The plugin API cannot open the native menu, so the plugin draws its own:
  due date (Today, Tomorrow, Next Monday, Date), mark done, start time tracking, estimate, toggle tags,
  move to another project, priority, week, category, open task details, delete task (with a second click).
- Priority (P1–P3) is shown on cards. It is set through `updateTask` with the `priority` field, which is not part
  of the public `types.ts`; it works only if the host accepts this field.
- The `priority` task field is labelled "Priority" in the pool filter and sort.

## 0.4.0 — 2026-11-08

The planner is split into three pages: Planning, Week and Kanban.

- **Planning:** unplanned pool on the left, six upcoming weeks on the right with load per category and week total.
  Click a week to make it the target of the pool buttons; drop tasks onto any week.
- **Week:** categories as columns (Unsorted, University, Career, Personal by default). New tasks of the week go to
  Unsorted; drag a card to sort it. Edit the estimate in hours right on the card.
- **Categories and limits are global:** rename, add, delete and reorder categories once for all weeks.
  Each category has its own hour limit, and the week has a total limit.
- **Kanban:** current week with To do / In progress / Done columns and a category filter.
  Moving a card to Done marks the task done in Super Productivity.
- New header button and shortcut "Week kanban"; the existing button opens Planning.
- Filtered lists from 0.2–0.3 are replaced by manual categories. Old lists become categories,
  the weekly limit of "All tasks of the week" becomes the week limit.
- Task entries now store week, category and kanban status as JSON. Entries of 0.1–0.3 are still read.

## 0.3.0 — 2026-11-08

UX fixes after an expert review of the planner.

- Layout no longer overflows on narrow screens (phones, narrow windows).
- Unplanned pool: rows are selected by clicking the row; the checkbox now only means "done".
- Filter editor: tags and projects are toggle chips instead of a Ctrl+click multi-select; the Today tag is hidden.
- Filter editor: fields are grouped (main, time, dates, issue tracker, other fields).
- Lists are shown first; "All tasks of the week" is collapsed while lists exist.
- Buttons have text labels: "→ week 45", "← W44", "W46 →", "Unplan".
- Pool badges say "over limit" with a tooltip that shows the numbers.
- Task meta shows "estimate 3h" and "spent 1h" instead of "0m / 3h".
- List hours are labelled "planned", with "done X of Y" below.
- Week chips show planned hours against the weekly limit.
- Toast with Undo after adding, moving and removing tasks; over-limit warnings appear in the same toast.
- Drag handle on draggable rows; hint above the pool.
- Esc or Cancel with unsaved editor changes asks for confirmation.
- "Add selected" button is hidden until something is selected.

## 0.2.0 — 2026-11-08

Distributed as 1.1.0 before the version reset.

- Unplanned pool with configurable filter and multi-key sort over all task fields.
- Custom lists with filter, sort and an hour limit per week; inline limit editing.
- Over-limit banner, red cards and a warning when a list exceeds its limit.
- List of all tasks of the week with its own sort and limit.
- Drag and drop between pool, week and week chips.

## 0.1.0 — 2026-11-08

Distributed as 1.0.0 before the version reset.

- Attach tasks to ISO weeks from the task context menu.
- Week planner view: navigation, progress, overdue tasks, quick add.
- Startup and new-week notifications.
