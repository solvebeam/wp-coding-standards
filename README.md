# SolveBeam WordPress Coding Standards

SolveBeam WordPress Coding Standards for [PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer).

This package is based on version `2.5.0` of the [Pronamic WordPress Coding Standards](https://github.com/pronamic/wp-coding-standards).

## Installation

```sh
composer config allow-plugins.dealerdirect/phpcodesniffer-composer-installer true
composer require --dev solvebeam/wp-coding-standards
```

The [Composer installer plugin](https://github.com/PHPCSStandards/composer-installer) registers the `SolveBeamWP` standard with PHP_CodeSniffer.

## Usage

Create a `phpcs.xml.dist` file in the root of your project:

```xml
<?xml version="1.0"?>

<ruleset name="My Plugin">
	<file>.</file>

	<!-- Minimum WordPress version of your project. -->
	<config name="minimum_wp_version" value="7.0" />

	<!-- Minimum PHP version of your project. -->
	<config name="testVersion" value="8.4-" />

	<rule ref="SolveBeamWP" />
</ruleset>
```

Then run:

```sh
vendor/bin/phpcs
```

## Versions

This standard does not set the minimum PHP and WordPress versions, so always set `testVersion` and `minimum_wp_version` in your own `phpcs.xml.dist`. PHP_CodeSniffer processes the configuration of an included standard last, so a project would not be able to override versions set by this standard.

- `testVersion` is required. Without it, PHPCompatibility stops with an error on every file on PHP `8.1` and higher: `trim(): Passing null to parameter #1 ($string) of type string is deprecated`.
- `minimum_wp_version` falls back to the default of the WordPress Coding Standards.

For new projects we support the last 3 major releases of PHP and WordPress.

### PHP

- `8.6`
- `8.5`
- `8.4`

https://www.php.net/supported-versions.php

### WordPress

- `7.2`
- `7.1`
- `7.0`

https://wordpress.org/download/releases/

## Arguments

| Argument | Description |
|---|---|
| `<arg name="colors" />` | Use colors in output. |
| `<arg name="extensions" value="php" />` | Only check files with the `php` extension. |
| `<arg name="parallel" value="8" />` | Check 8 files in parallel. |
| `<arg value="sp" />` | Show sniff codes and progress. |

https://github.com/PHPCSStandards/PHP_CodeSniffer/wiki/Usage

## Rules

### PHPCompatibilityWP

https://github.com/PHPCompatibility/PHPCompatibilityWP

Set the PHP versions to check for in your project, for example PHP `8.4` and higher:

```xml
<config name="testVersion" value="8.4-" />
```

The current stable version of the underlying [PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility) package (`9.3.5`) knows very little about changes in PHP 8. Support for PHP 8 comes with version `10`, which is still in alpha.

### VariableAnalysis

https://github.com/sirbrillig/phpcs-variable-analysis

### WordPress

https://github.com/WordPress/WordPress-Coding-Standards

Set the minimum WordPress version to check for in your project, for example `7.0`:

```xml
<config name="minimum_wp_version" value="7.0" />
```

https://github.com/WordPress/WordPress-Coding-Standards/wiki/Customizable-sniff-properties#minimum-wp-version-to-check-for-usage-of-deprecated-functions-classes-and-function-parameters

### WordPressVIPMinimum

https://github.com/Automattic/VIP-Coding-Standards

### WordPress-VIP-Go

https://github.com/Automattic/VIP-Coding-Standards

This standard lowers the severity of some rules. PHP_CodeSniffer hides messages with a severity below `5` by default, such as the warning about undefined variables. Use `--severity=1` to show them.

### Generic.Arrays.DisallowLongArraySyntax

Arrays must use the short syntax, see [`Universal.Arrays.DisallowShortArraySyntax`](#universalarraysdisallowshortarraysyntax).

## Exclusions

### `WordPress.Files.FileName.InvalidClassFileName`

The [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/#naming-conventions) prefix class file names with `class-`, for example `class-wp-error.php`. We use [PSR-4](https://www.php-fig.org/psr/psr-4/) autoloading and therefore deviate from this.

### `WordPress.Files.FileName.NotHyphenatedLowercase`

The [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/#naming-conventions) require lowercase file names with hyphens, for example `my-plugin-name.php`. We use [PSR-4](https://www.php-fig.org/psr/psr-4/) autoloading and therefore deviate from this.

### `Universal.Arrays.DisallowShortArraySyntax`

The [WordPress PHP Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/#declaring-arrays) require the long array syntax, `array( 1, 2, 3 )`. We use the short array syntax, `[ 1, 2, 3 ]`.

## Development

```sh
composer install
composer test
```

## License

GPL-2.0-or-later
