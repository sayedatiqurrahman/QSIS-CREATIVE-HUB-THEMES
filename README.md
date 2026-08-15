# QSIS-CREATIVE-HUB-THEMES

Design & template repository for the **Creative Hub** in [IIUC-ARMS](https://github.com/sayedatiqurrahman/QSIS-ARMS-v2).

## Layout

```
assets/iiuc-logo.png          Shared university logo (raw URL referenced by designs)
themes/<design-id>/
  design.html   Raw HTML (inline CSS) with data-field-type attributes
  design.json   Metadata: name, language, page size, editable fields
  preview.svg   Thumbnail shown in the gallery
community/<full_name-metric_id@email_design_sn>/
  design.html
  design.json
  thumbnail.webp
  assets/bg.png (only for manual canvas designs — flattened background)
manifest.json    Index of default themes
authors.json     Contributor design counts
```

## How a design connects to the Form Fill-up

Every editable piece of text in a design carries a `data-field-type`
attribute. Each **unique type becomes one input** in the fill-up form, and the
value the user types replaces the placeholder text:

```html
<div data-field-type="student_name">Your Name Here</div>
<div data-field-type="department">Department of ...</div>
```

Known field types: `university_name`, `department`, `thesis_title`,
`degree_name`, `assignment_title`, `course_title`, `course_code`,
`student_name`, `student_id`, `supervisor_name`, `teacher_name`,
`semester_year`, `submission_date`. New types are allowed — a human label is
derived from the type name.

## Templates can also be written in Markdown

Write the same design as plain Markdown and use `{{field_type}}` (or
`{{field_type:Custom Label}}`) placeholders. The Creative Hub converts them to
`<span data-field-type="field_type">` spans inside an A4 page with the IIUC
logo. Headings, lists, tables, `---` rules and `**bold**`/`*italic*`/`[links]`
are supported.

## Manual canvas designs

Designs built in the canvas editor are published as:

- `design.html` — an A4 page with the flattened background as an
  absolutely-positioned `<img>` and one positioned `<div data-field-type>`
  per assigned form field (matching exactly where the text sat on the page).
- `assets/bg.png` — the flattened page background (everything except the
  assigned fields).

## Publish your own design

Publish from the Creative Hub inside IIUC-ARMS. Published designs:

- Live in a snake_case folder named `full_name-metric_id@email_design_sn`
  (e.g. `sayed_atiqur_rahman-q233099@ugrad.iiuc.ac.bd_design_01`).
- Must be Raw HTML with **inline CSS/Tailwind** and a required
  `thumbnail.webp`.
- Must carry at least one `data-field-type` attribute (or `{{field}}`
  placeholder) — otherwise the design is rejected, because those attributes
  power the Form Fill-up mode for every other user.

Each publish also increments the author's design count in `authors.json`, and
the author appears on the IIUC-ARMS [Contributors](https://iiuc-arms.eu.cc/contributors) page.

## IIUC logo

The logo lives at `assets/iiuc-logo.png` and is referenced from designs by its
absolute raw URL:

```
https://raw.githubusercontent.com/sayedatiqurrahman/QSIS-CREATIVE-HUB-THEMES/main/assets/iiuc-logo.png
```

Use `crossorigin="anonymous"` on the `<img>` so the app can rasterize the page
for exports and thumbnails.
