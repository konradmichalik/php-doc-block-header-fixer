# Configuration

Every option the rule `KonradMichalik/docblock_header_comment` accepts, whichever of the three ways from [Usage](usage.md) builds it. `DocBlockHeader::create()` and `::fromComposer()` take the same options as named parameters.

| Option | Builder parameter | Type | Default | Effect |
| --- | --- | --- | --- | --- |
| [`annotations`](#annotations) | first argument of `create()` | `array<string, string\|list<string>\|array{value, strategy}\|null>` | `[]` | Tags to enforce or append |
| [`preserve_existing`](#preserve_existing) | `preserveExisting` | `bool` | `true` | Keep what the configuration does not mention |
| [`separate`](#separate) | `separate` (`Separate` enum) | `'top'\|'bottom'\|'both'\|'none'` | `'none'` | Blank lines around a new DocBlock |
| [`add_structure_name`](#add_structure_name) | `addStructureName` | `bool` | `false` | Structure name as the first line |
| [`replace_stale_structure_name`](#replace_stale_structure_name) | `replaceStaleStructureName` | `bool` | `false` | Rewrite a former structure name instead of prepending |
| [`ensure_spacing`](#ensure_spacing) | `ensureSpacing` | `bool` | `true` | Move the structure onto its own line after a DocBlock |

## `annotations`

```php
'annotations' => [
    'author' => 'Jane Doe <jane@example.com>',
    'internal' => null,
    'phpstan-type' => ['TInvoiceLine', 'TInvoiceTotal'],
],
```

DocBlock annotations to add to classes, interfaces, traits and enums. A value is a string, a list of strings (repeats the tag once per entry) or `null` for a bare tag such as `@internal`.

By default a configured tag is enforced: an existing occurrence is rewritten to the configured value and duplicates of the same tag collapse into one. To keep foreign entries instead, use the strategy form:

```php
'annotations' => [
    'author' => ['value' => 'Jane Doe <jane@example.com>', 'strategy' => 'append'],
],
```

`append` adds the configured value only if it is missing and leaves every other `@author` line alone, useful when a file already lists other authors.

## `preserve_existing`

```php
'preserve_existing' => false, // discard the existing DocBlock and rebuild it from the configuration
```

With `true` (the default), everything the configuration does not mention is kept: descriptions, other annotations, ordering. The configured annotations themselves are still enforced, unless their strategy is `append`.

An annotation sitting on the opening (`/**`) or closing (`*/`) line of an existing multi-line DocBlock is left alone, since rewriting it would take the delimiter with it. A single-line DocBlock such as `/** Handles requests. */` is expanded first, so its content is kept and enforced like any other line.

> [!WARNING]
> With `false`, every tag the configuration does not name is lost, including tags that static analysis depends on, such as `@template`, `@extends` and `@implements`.

## `separate`

```php
'separate' => 'top',
```

| Value | Effect |
| --- | --- |
| `top` | One blank line before a new DocBlock |
| `bottom` | One blank line after it |
| `both` | Both |
| `none` | Neither |

> [!NOTE]
> `no_blank_lines_after_phpdoc` (part of `@Symfony`) removes the `bottom` blank line again.

## `add_structure_name`

```php
'add_structure_name' => true,
```

Adds the structure name as the DocBlock's first line:

```php
/**
 * InvoiceRepository.
 *
 * @author Jane Doe <jane@example.com>
 */
final class InvoiceRepository
```

If the existing first line is something else, the name is prepended above it rather than replacing it.

## `replace_stale_structure_name`

```php
'add_structure_name' => true,
'replace_stale_structure_name' => true,
```

With `add_structure_name`, rewrites an existing first line that is a bare identifier followed by a dot (`OldName.`) instead of prepending, so a renamed class does not accumulate its former name.

> [!WARNING]
> A one-word description such as `Deprecated.` or `Helper.` is indistinguishable from a former name and gets rewritten too.

## `ensure_spacing`

```php
'ensure_spacing' => false,
```

With `true` (the default), moves the structure onto its own line after an existing DocBlock that shares its line, e.g. `/** @internal */ final class InvoiceRepository`. A newly inserted DocBlock is always followed by a newline regardless of this option.
