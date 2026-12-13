# Background

## Interplay with other fixers

`general_phpdoc_annotation_remove` runs before this fixer. If both name the same tag, the remove rule deletes it and this fixer adds it back after the other tags of the DocBlock. The tag stays, moves to the end of the DocBlock on the first run, and later runs change nothing. Drop the tag from one of the two rules.

```php
'general_phpdoc_annotation_remove' => ['annotations' => ['author']], // removes @author, then the next rule adds it back
'KonradMichalik/docblock_header_comment' => ['annotations' => ['author' => 'Jane Doe']],
```

## Known limitations

A DocBlock at the top of a file counts as the class DocBlock when nothing but whitespace separates it from the class. The two cannot be told apart, so the configured annotations are enforced inside the header. With `'license' => 'MIT'`, the `@license proprietary` below is rewritten to `@license MIT`:

```php
<?php
/**
 * @license proprietary
 */
class Foo {}
```

A `namespace`, `declare` or `use` statement in between keeps the header untouched, and the class gets its own DocBlock.
