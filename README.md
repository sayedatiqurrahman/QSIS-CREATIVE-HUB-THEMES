# QSIS-CREATIVE-HUB-THEMES

Design & template repository for the **Creative Hub** in [IIUC-ARMS](https://github.com/sayedatiqurrahman/QSIS-ARMS-v2).

## Layout

```
themes/<design-id>/
  design.html   Raw HTML (inline CSS) with data-field-type attributes
  design.json   Metadata: name, language, page size, editable fields
  preview.svg   Thumbnail shown in the gallery
community/<full_name-metric_id@email_design_sn>/
  design.html
  design.json
  thumbnail.webp
manifest.json    Index of default themes
authors.json     Contributor design counts
```

## Publish your own design

Publish from the Creative Hub inside IIUC-ARMS. Published designs:

- Live in a snake_case folder named `full_name-metric_id@email_design_sn`
  (e.g. `sayed_atiqur_rahman-q233099@ugrad.iiuc.ac.bd_design_01`).
- Must be Raw HTML (or JSON state) with **inline CSS/Tailwind** and a
  required `thumbnail.webp`.
- Must use custom `data-field-type` attributes (e.g.
  `data-field-type="student_name"`) on every editable element — otherwise the
  design is rejected, because those attributes power the Form Fill-up mode for
  every other user.

Each publish also increments the author's design count in `authors.json`, and
the author appears on the IIUC-ARMS [Contributors](https://iiuc-arms.eu.cc/contributors) page.
