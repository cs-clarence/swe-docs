# User docs

## Scope

How to organize and structure documents for users of a product or library. For choosing the type of an individual document, see [choosing-a-type](choosing-a-type.md); for documents kept with the code for contributors, see [developer-docs](developer-docs.md).

## Guidelines

### Group user docs by document type

Organize top-level user documentation by the reader's need following [Diátaxis](https://diataxis.fr/) — tutorials, how-to guides, reference, and explanation — rather than by internal code structure or feature history, so readers can navigate by what they want to do ([choosing-a-type](choosing-a-type.md#choose-the-type-by-what-the-reader-needs)).

### Provide a clear entry point and navigation

Link to user documentation from the [project README](project-readme.md#link-instead-of-containing), and include an index page that routes readers to each type by need when a project has more than a handful of documents. Readers should not have to scan a file list to find where to start.

### Keep user docs separate from developer docs

Do not mix contributor setup, internal module overviews, design docs, or decision records into user-facing sections; place them according to [developer-docs](developer-docs.md#keep-developer-docs-with-the-code) and [design-docs](../../planning/design-docs.md). Mixing audiences buries user answers under internal detail.

### Keep generated reference separate from hand-written docs

Separate source-generated reference ([generate from the source where possible](reference.md#generate-from-the-source-where-possible)) from hand-written guides, tutorials, and explanations, so regeneration cannot overwrite hand-written prose and readers can tell what is authoritative. Where reference lives in the product itself, link to it or state where to find it ([treat in-code descriptions as the user's reference](reference.md#treat-in-code-descriptions-as-the-users-reference)).

### Route between areas with links, not copies

Keep tutorials, how-to guides, reference, explanation, and [release notes](release-notes.md) in their own areas and link across them where readers switch needs ([link between types instead of mixing them](choosing-a-type.md#link-between-types-instead-of-mixing-them), [link to facts instead of copying them](documentation.md#link-to-facts-instead-of-copying-them)). For example, link guides to reference for options and release notes to how-to guides for multi-step migrations.

### Scale the structure with the project

Start small and add subdirectories only when a section grows or serves a distinct reader need ([split a document that serves two needs](choosing-a-type.md#split-a-document-that-serves-two-needs)). Empty directories and stub pages mislead readers into thinking documentation exists.

## Examples

A layout for a project with several user-facing documents:

```text
README.md               # Entry point: overview, quickstart, links to docs
CHANGELOG.md            # Release notes
docs/
  README.md             # Navigation hub routing readers by need
  tutorials/            # Learning-oriented (e.g. getting-started)
  how-to/               # Task-oriented, named by goal
  reference/            # Fact lookup mirroring the product interface (generated where possible)
  explanation/          # Concepts, trade-offs, and limits
```

## Exceptions

A small project may hold its user documentation in clearly labelled sections of the [project README](project-readme.md) or a single folder until it has enough documents to warrant subdirectories. A product whose reference is surfaced directly in the interface (such as command-line help or graphical labels) may omit a separate reference directory.
