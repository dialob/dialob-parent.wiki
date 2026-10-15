# DigiExpress Form Runner: UI & UX Property Reference

Dialob forms executed via the DigiExpress form engine support layout and input configuration via the item `props` object and `view` attributes. This guide outlines all supported UI configurations for styling groups, configuring form controls, formatting numeric values, and applying completion-blocking validations.

---

## Group Layout and Structure

Groups, rowgroups, and surveygroups control the grid layout, visual nesting, and collapsible state of child questions.

### Configuration Properties

| Item Type | Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- | :--- |
| `group` | `view` | `"page"` | Renders the group as an independent form page/step. |
| `group`, `rowgroup` | `props.columns` | `1`, `2`, `3` *(int or string)* | Sets multi-column grid layout for nested items. |
| `group`, `rowgroup`, `surveygroup` | `props.border` | `true`, `false` | Renders a visual card border around the section. |
| `group`, `rowgroup` | `props.collapsible` | `true`, `false` | Enables expanding and collapsing of the section container. |
| `rowgroup` | `canRemoveRowWhen` | *DEL Expression* | Conditional logic controlling row deletion (e.g., `count(rowgroup1) > 1`). |

---

## Text Inputs and Text Areas

The `text` item type defaults to a standard single-line input, but can be switched to multi-line text boxes with character constraints or specialized controls.

### Configuration Properties

| Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- |
| `view` | `"text"` *(default)*, `"textBox"` | Switches between standard input and multi-line textarea. |
| `props.rows` | `1` to `20` *(string or int)* | Specifies visible row height for `view: "textBox"`. |
| `props.charLimit` | Positive integer *(string or int)* | Sets maximum character input limit. |
| `props.border` | `true`, `false` | Toggles input outline emphasis. |
| `props.controlType` | `"fileUpload"` | Renders a file upload component instead of plain text. |

---

## Selection and Choice Inputs

Control choices using list pickers, radio groups, and standalone checkboxes.

### Configuration Properties

| Item Type | Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- | :--- |
| `boolean` | `props.variant` | `"singleCheckbox"` | Renders a single checkbox rather than standard toggle/radio. |
| `list` | `props.variant` | `"autocomplete"` | Searchable dropdown input with autocomplete filtering. |
| `list` | `props.variant` | `"radio"`, `"list-radio"` | Renders all options as visible radio buttons. |
| `multichoice` | `props.variant` | `"radio"` | Renders items as multi-select options using radio/pill styling. |
| `survey` | `view` | `"survey"` | Matrix-style rating line within a parent `surveygroup`. |

---

## Date and Time Inputs

Standard date selectors provide full day/month/year picking, but can be scoped to specific granularities.

### Configuration Properties

| Item Type | Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- | :--- |
| `date` | `props.variant` | `"year"` | Restricts selection exclusively to the year. |
| `time` | *(default)* | — | Standard time picker (HH:mm format). |

---

## Numeric and Currency Inputs

Numeric fields format inputs and display trailing currency or unit indicators.

### Configuration Properties

| Item Type | Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- | :--- |
| `number`, `decimal` | `props.currency` | String (e.g., `"€"`, `"$"`, `"kg"`) | Appends the unit symbol to the input field. |

---

## Notes, Markdown, and Blocking Validations

Note fields support rich text, dynamic value interpolation, and submission-blocking alert banners.

### Configuration Properties

| Attribute / Property | Allowed Values | Description |
| :--- | :--- | :--- |
| `props.style` | `"normal"` | Renders standard Markdown text, lists, tables, links, and blockquotes. |
| `props.style` | `"error"` | Renders a styled alert container. |
| `view` | `"validation"` | Blocks the form submission/completion action while active. |

### Dynamic Interpolation

Field values can be embedded dynamically directly into note labels using `{variableName}` syntax. For example, a note label can be configured as: `Recorded: **{firstName} {lastName}** on {eventDate}.`

### Submission-Blocking Validation

To halt the submission flow until specific criteria are met, combine `view: "validation"` with `props.style: "error"` and an `activeWhen` condition. Ensuring the note field is also marked as `required: "true"` enforces the hard stop within the engine.