# Changelog

## 4.0.6 - 2026-12-28

### Fixed
- Fixed shortcodes losing the `context` passed to the filter when an earlier shortcode’s template also used a Shortcodes filter.
- Fixed a template set in the `beforeRender` event also being used for later shortcodes of the same name.

## 4.0.5 - 2026-10-05

### Fixed
- Fixed a medium-severity resource exhaustion vulnerability.

## 4.0.4 - 2026-10-02

### Fixed
- Fixed a moderate-severity cross-site scripting vulnerability.
- Fixed a low-severity cross-site scripting vulnerability.

## 4.0.3 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.

## 4.0.2 - 2026-06-05

### Added
- Add `shortcodes_blocks` Twig filter for block-level shortcodes in rich text fields.

## 4.0.1 - 2025-07-18

### Changed
- Update English translations.

## 4.0.0 - 2024-05-12

### Changed
- Now requires PHP `8.2.0+`.
- Now requires Craft `5.0.0+`.

## 3.0.1 - 2025-07-18

### Changed
- Update English translations.

### Fixed
- Fix description.

## 3.0.0 - 2022-08-22

### Changed
- Now requires PHP `8.0.2+`.
- Now requires Craft `4.0.0+`.

## 2.0.0 - 2022-08-22

> {note} The plugin’s package name has changed to `verbb/shortcodes`. Shortcodes will need be updated to 2.0 from a terminal, by running `composer require verbb/shortcodes && composer remove samhernandez/craft-shortcodes`.

### Changed
- Migration to `verbb/shortcodes`.
- Now requires Craft 3.7+.

## 1.0.5 - 2020-11-29

### Changed
- Updates shortcodes library.

## 1.0.4 - 2020-03-10

- Version bump.

## 1.0.3 - 2020-02-29

### Fixed
- Fixes schema version for project config compatibility.

## 1.0.2 - 2019-05-16

### Fixed
- Fixes version in composer.json.

## 1.0.1 - 2019-03-06

### Fixed
- Fixes potential errors when Twig filters are chained in a template before the filter provided by this plugin.

## 1.0.0 - 2018-11-27

### Added
- Initial release
