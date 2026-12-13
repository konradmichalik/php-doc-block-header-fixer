# Usage

Three ways to register the fixer in `.php-cs-fixer.php` and configure the rule `KonradMichalik/docblock_header_comment`. They build the same rule array; pick whichever fits your config file.

## Configure the rule with a plain array

The most explicit way: the array goes straight into `setRules()`.

```php
<?php
// ...
return (new PhpCsFixer\Config())
    // ...
    ->registerCustomFixers([
        new KonradMichalik\PhpDocBlockHeaderFixer\Rules\DocBlockHeaderFixer(),
    ])
    ->setRules([
        'KonradMichalik/docblock_header_comment' => [
            'annotations' => [
                'author' => 'Jane Doe <jane@example.com>',
                'license' => 'MIT',
            ],
            'preserve_existing' => true,
            'separate' => 'none',
            'add_structure_name' => true,
        ],
    ])
;
```

`php-cs-fixer fix` now adds the structure name, `@author` and `@license` to every class, interface, trait and enum.

## Configure the rule with the builder

`DocBlockHeader::create()` validates and normalizes the annotations when the config file runs, not when PHP-CS-Fixer resolves the array, and its named arguments get IDE autocomplete.

```php
<?php
// ...
return (new PhpCsFixer\Config())
    // ...
    ->registerCustomFixers([
        new KonradMichalik\PhpDocBlockHeaderFixer\Rules\DocBlockHeaderFixer(),
    ])
    ->setRules(
        KonradMichalik\PhpDocBlockHeaderFixer\Generators\DocBlockHeader::create(
            [
                'author' => 'Jane Doe <jane@example.com>',
                'license' => 'MIT',
            ],
            preserveExisting: true,
            separate: \KonradMichalik\PhpDocBlockHeaderFixer\Enum\Separate::None,
            addStructureName: true,
        )->toArray(),
    )
;
```

`toArray()` returns the complete rule array, so pass it to `setRules()` directly. Combined with other rules, spread it: `->setRules(['@PER-CS' => true, ...DocBlockHeader::create([...])->toArray()])`. Passing it inside another array (`[...->toArray()]`) makes PHP-CS-Fixer abort with an invalid rule name. The parameter for each option is listed in [Configuration](configuration.md).

## Read authors and licence from `composer.json`

`DocBlockHeader::fromComposer()` reads `author` (from the `authors` array) and `license` from `composer.json`, so the DocBlock header never drifts out of sync with the package metadata.

```php
<?php
// ...
return (new PhpCsFixer\Config())
    // ...
    ->registerCustomFixers([
        new KonradMichalik\PhpDocBlockHeaderFixer\Rules\DocBlockHeaderFixer(),
    ])
    ->setRules(
        KonradMichalik\PhpDocBlockHeaderFixer\Generators\DocBlockHeader::fromComposer(
            additionalAnnotations: ['copyright' => '2026 Acme Billing GmbH'],
        )->toArray(),
    )
;
```

Every class, interface, trait and enum now carries the package's `@author` and `@license`, plus the `@copyright` from `additionalAnnotations`.

| Parameter | Default | Effect |
| --- | --- | --- |
| `composerJsonPath` | `'composer.json'` | Path to the file, relative to the working directory |
| `additionalAnnotations` | `[]` | Tags `composer.json` has no field for, such as `@copyright`. They land on every structure |
| All other options of `create()` | as in [Configuration](configuration.md) | The same options as `create()` |

- **Licence:** a `license` array is Composer's "or" choice and is written as `@license (MIT or GPL-3.0-or-later)`.
- **Overrides:** a key in `additionalAnnotations` that also exists in the autodiscovered set (`author` or `license`) overrides the Composer-derived value instead of merging with it.

All three ways accept any syntactically valid tag, not only `author` and `license`, for example `template` or `phpstan-type`.
