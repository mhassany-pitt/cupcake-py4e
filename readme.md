# Journey Structure and Inheritance in Cupcake

Each learning journey in Cupcake is defined by a Git repository whose root contains a `meta.yaml` file. That file declares journey identity metadata and the hierarchical table of contents (TOC).

## Structure of `meta.yaml`

### Top-level fields
- `path`: (String, required) Lowercase journey slug (e.g. `py4e`). Must match `^[a-z0-9][a-z0-9-]{0,63}$`.
- `title`: (String, required) Display name of the journey (max 160 characters).
- `description`: (String, required) Short summary of the journey (max 1000 characters).
- `author`: (String, required) Author or attribution credit (max 160 characters).
- `license`: (String, optional) License identifier for the materials (e.g. `CC BY-NC-SA`).
- `extends`: (String, optional) GitHub HTTPS repository URL of the parent journey to inherit from. May include `/tree/<branch>`.
- `files`: (Array, required) Hierarchical list of chapters and lessons.

### File / chapter entry fields
- `name`: The physical filename or directory name on disk.
- `title`: The display title in the UI Table of Contents (derived from `name` if omitted).
- `files`: (Array, optional) Sub-files/lessons when the item is a chapter directory.
- `order`: (Number, optional) Explicit order override when merging with a parent.
- `exclude`: (Boolean, optional) Set to `true` to exclude a file inherited from the parent journey.
- `hidden`: (Boolean, optional) Set to `true` to hide the file from the TOC list.

> Note: Runtime settings such as `logEndpoint` and `plugins` are managed by the instructor in Cupcake, not declared in `meta.yaml`.

---

## How Inheritance Works

Journeys can extend other journeys using the `extends` key with a GitHub repository URL.

1. **Path Resolution**: When a lesson or asset is requested, the system starts in the leaf journey. If the file is not found, it walks up the pulled inheritance chain (via `extends`) until it finds the file in a parent journey.
2. **Metadata Merging**: Parent and child `meta.yaml` configs are merged recursively:
   - Child identity fields (`path`, `title`, `description`, `author`) always win.
   - Child journey files can override parent journey files of the same `name`.
   - If a child configures a file with `exclude: true`, that file is removed from the merged tree.
   - Files can be explicitly reordered using the `order` attribute.

---

## Examples

### Parent Journey (`meta.yaml`)
```yaml
path: py4e
title: Python for Everybody
description: A hands-on introduction to programming and data handling with Python.
author: Charles R. Severance
license: CC BY-NC-SA
files:
  - name: why-should-you-learn-to-write-programs
    title: Why Should You Learn to Write Programs
    files:
      - name: introduction.md
        title: Introduction
      - name: setup.md
        title: Setup Guide
```

### Child Journey Extending Parent
```yaml
path: py4e-custom
title: Python for Everybody (Custom)
description: A customized fork of Python for Everybody for our course.
author: Course Staff
extends: https://github.com/org/cupcake-py4e
files:
  - name: why-should-you-learn-to-write-programs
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
- The child journey inherits content from `https://github.com/org/cupcake-py4e`.
- The `setup.md` lesson from the parent is excluded.
- A new file `custom-instructions.md` is added to the chapter at order `2`.
- Requests for other parent lessons (for example `introduction.md`) resolve automatically from the parent repository.
