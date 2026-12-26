# Smiley Package Installation Plugin

Installs new smileys.

## Components

Each smiley is described as an `<smiley>` element with the mandatory attribute `name`.

### `<title>`

Short human readable description of the smiley.

Since WoltLab Suite 6.3, the title may also be the name of a language item to provide a localized title, for example `com.example.foo.smiley.bar`.
The value is recognized as the name of a language item if it consists of at least three segments that are separated by dots.
The title of the smiley is synchronized with the language item whenever a package is installed or updated or a language is added, unless the title has been modified by an administrator.

### `<path(2x)?>`

!!! warning "The files must be installed using the [file](file.md) PIP."

File path relative to the root of WoltLab Suite Core.
`path2x` is optional and being used for High-DPI screens.

### `<aliases>`

<span class="label label-info">Optional</span>

List of smiley aliases.
Aliases must be separated by a line feed character (`\n`, U+000A).

### `<showorder>`

<span class="label label-info">Optional</span>

Determines at which position of the smiley list the smiley is shown.

## Example

{jinja{ codebox(
  title="smiley.xml",
  language="xml",
  filepath="package/pip/smiley.xml"
) }}
