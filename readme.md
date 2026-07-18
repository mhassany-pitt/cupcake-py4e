# Journey Structure and Inheritance in Cupcake

Each learning journey in Cupcake is defined by a directory in `cupcake-journeys/` and configured via a `meta.yaml` file.

## Structure of `meta.yaml`

The `meta.yaml` file at the root of a journey defines the path, name, and hierarchical table of contents (TOC) of the journey.

### Fields:
- `path`: (String) The unique identifier/slug for the journey (e.g. `py4e`).
- `extends`: (String, Optional) The parent journey ID from which this journey inherits its structure and files.
- `logEndpoint`: (String, Optional) Custom URL endpoint to send telemetry and event logs to.
- `files`: (Array) The hierarchical list of chapters and lessons.
  - `name`: The physical filename or directory name on disk.
  - `title`: The display title in the UI Table of Contents.
  - `files`: (Array, Optional) Sub-files/lessons if the item is a chapter directory.
  - `order`: (Number, Optional) Explicit order override.
  - `exclude`: (Boolean, Optional) Set to `true` to exclude a file inherited from the parent journey.
  - `hidden`: (Boolean, Optional) Set to `true` to hide the file from the TOC list.

---

## How Inheritance Works

Journeys can extend other journeys using the `extends` key.

1. **Path Resolution**: When a lesson or asset is requested, the system starts checking the leaf journey. If the file is not found, it traverses up the inheritance chain (via `extends`) until it finds the file in a parent journey.
2. **Metadata Merging**: The configuration defined in `meta.yaml` is merged recursively from parent to child:
   - Child properties override parent properties.
   - Child journey files can override parent journey files.
   - If a child journey configures a file with `exclude: true`, that file is excluded from the merged tree.
   - Files can be explicitly reordered using the `order` attribute.

---

## Examples

### Parent Journey (`py4e/meta.yaml`)
```yaml
path: py4e
logEndpoint: http://localhost:3000/api/log
files:
  - name: introduction
    title: Introduction
    files:
      - name: welcome.md
        title: Welcome to the Course
      - name: setup.md
        title: Setup Guide
```

### Child Journey Extending Parent (`py4e-custom/meta.yaml`)
```yaml
path: py4e-custom
extends: py4e
logEndpoint: http://custom-telemetry.org/logs
files:
  - name: introduction
    files:
      # Exclude parent's setup guide
      - name: setup.md
        exclude: true
      # Add a custom child-only lesson
      - name: custom-instructions.md
        title: Custom Lab Instructions
        order: 2
```
In this example:
- Telemetry logs are routed to `http://custom-telemetry.org/logs`.
- The `setup.md` lesson from the parent is hidden/excluded.
- A new file `custom-instructions.md` is added to the introduction chapter at order `2`.
- Any requests to `welcome.md` fallback automatically to resolving the file from the parent `py4e` directory.

