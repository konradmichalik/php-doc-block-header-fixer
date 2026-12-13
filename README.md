<div align="center">

![icon](icon.png)

# Php DocBlock Header Fixer

[![Coverage](https://img.shields.io/coverallsCoverage/github/konradmichalik/php-doc-block-header-fixer?logo=coveralls)](https://coveralls.io/github/konradmichalik/php-doc-block-header-fixer)
[![CGL](https://img.shields.io/github/actions/workflow/status/konradmichalik/php-doc-block-header-fixer/cgl.yml?label=cgl&logo=github)](https://github.com/konradmichalik/php-doc-block-header-fixer/actions/workflows/cgl.yml)
[![Tests](https://img.shields.io/github/actions/workflow/status/konradmichalik/php-doc-block-header-fixer/tests.yml?label=tests&logo=github)](https://github.com/konradmichalik/php-doc-block-header-fixer/actions/workflows/tests.yml)
[![Supported PHP Versions](https://img.shields.io/packagist/dependency-v/konradmichalik/php-doc-block-header-fixer/php?logo=php)](https://packagist.org/packages/konradmichalik/php-doc-block-header-fixer)

</div>

PHP-CS-Fixer ships rules for DocBlock content and spacing, but none of them add or enforce header annotations such as `@author` and `@license` before a class, interface, trait or enum. Keeping those in sync by hand means every renamed class or licence change turns into a manual find-and-replace across the codebase. This package adds a configurable PHP-CS-Fixer rule that generates and enforces the annotations you configure, while leaving the rest of an existing DocBlock, descriptions, other tags, ordering untouched.

## ✨ Features

- [**Configurable annotations**](docs/configuration.md): add any tag (`@author`, `@license`, `@template`, `@phpstan-type`, …), each enforced or appended independently
- [**Composer autodiscovery**](docs/usage.md#read-authors-and-licence-from-composerjson): `fromComposer()` reads authors and licence straight from `composer.json`, so the header never drifts from the package metadata
- [**Preserves existing DocBlocks**](docs/configuration.md#preserve_existing): descriptions, other tags and ordering survive; only the configured annotations are enforced
- [**Structure name summaries**](docs/configuration.md#add_structure_name): optionally prepend the class, interface, trait or enum name as the DocBlock's first line, with stale-name replacement on rename
- [**PHP-CS-Fixer compatible**](docs/background.md#interplay-with-other-fixers): avoids conflicts with `phpdoc_no_package`, `phpdoc_separation` and `no_blank_lines_after_phpdoc`

## 🔥 Installation

### Requirements

- PHP 8.2, 8.3, 8.4, 8.5 or 8.6
- `ext-tokenizer` (bundled with PHP by default)
- `friendsofphp/php-cs-fixer` ^3.14 (installed automatically as a dependency)

### Composer

[![Packagist](https://img.shields.io/packagist/v/konradmichalik/php-doc-block-header-fixer?label=version&logo=packagist)](https://packagist.org/packages/konradmichalik/php-doc-block-header-fixer)
[![Packagist Downloads](https://img.shields.io/packagist/dt/konradmichalik/php-doc-block-header-fixer?color=brightgreen)](https://packagist.org/packages/konradmichalik/php-doc-block-header-fixer)

```bash
composer require --dev konradmichalik/php-doc-block-header-fixer
```

## 🚀 Quick start

Register the fixer and read authors and licence straight from your `composer.json`:

```php
<?php
// ...
return (new PhpCsFixer\Config())
    // ...
    ->registerCustomFixers([
        new KonradMichalik\PhpDocBlockHeaderFixer\Rules\DocBlockHeaderFixer(),
    ])
    ->setRules([
        KonradMichalik\PhpDocBlockHeaderFixer\Generators\DocBlockHeader::fromComposer(addStructureName: true)->toArray(),
    ])
;
```

`php-cs-fixer fix` now gives a class without a DocBlock this header:

```php
<?php
/**
 * InvoiceRepository.
 *
 * @author Jane Doe <jane@example.com>
 * @license MIT
 */
final class InvoiceRepository
{
    public function findOpen(): array { return []; }
}
```

The same happens for interfaces, traits and enums. See [Usage](docs/usage.md) for the plain-array and object-oriented alternatives to `fromComposer()`.

## 📚 Documentation

| Chapter | What's inside |
| --- | --- |
| [Usage](docs/usage.md) | Configuring the rule as a plain array, with the builder, or from `composer.json` |
| [Configuration](docs/configuration.md) | All six options with type, default, builder parameter and example |
| [Background](docs/background.md) | Interplay with `general_phpdoc_annotation_remove` and the file-header limitation |

## 🧑‍💻 Contributing

Please have a look at [`CONTRIBUTING.md`](CONTRIBUTING.md).

## ⭐ License

This project is licensed under [GNU General Public License 3.0 (or later)](LICENSE.md).
