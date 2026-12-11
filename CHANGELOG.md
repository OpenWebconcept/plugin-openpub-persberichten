## [2.5.0]

### Chore

- Declare Meta Box in the `Requires Plugins` plugin header

## [2.4.0]

### Feat

- Declare REST API route args, so params are documented and validated by WordPress (malformed values now return a 400)

### Fix

- Only pass `limit` and `page` on to the query instead of every request param
- Only list published press releases, also for requests with credentials

## [2.3.2]

- Bump minimum PHP version to 7.4
- Fix PHP 8.2+ "Creation of dynamic property" deprecations on `Plugin::$settings` and `ConnectedField::$respository`
- Fix PHP 8.4 "Implicitly marking parameter as nullable" deprecations on `AbstractRepository::addGlobalField()` and `Persbericht::__construct()`
- Declare previously-implicit properties on `ConfigTest` and `PostTypeServiceProviderTest` so the test suite runs clean on PHP 8.2+
- Defer `load_plugin_textdomain()` to the `init` hook to silence the WordPress 6.7 "_load_textdomain_just_in_time was called incorrectly" notice

## [2.3.1]

- Only return published posts as as connect posts

## [2.3.0]

- Remove Embargo option

## [2.2.0]

- Add Embargo option

## [2.1.0]

### Feat

- Add featured image field to API response

## [2.0.4]

### Fix

- Use correct field name

## [2.0.3]

### Feat

- Add PHP 8.1 compatibility
- Add extra fields

## [2.0.2]

### Chore

- Update translations

## [2.0.1]

### Feat

- Add internal information field to single press-releases.
- Remove Meta Box Group dependency

## [2.0.0]

### Chore

- Remove laposta from plugin to theme.

## [1.0.7]

### Chore

- Add uninstall file.

## [1.0.6]

### Chore

- Small clean-up in unit tests.

## [1.0.5]

### Chore

- Small clean-up.

## [1.0.4]

### Fixes

- Typo getReployToEmail to getReplyToEmail.

## [1.0.3]

### Features

- Add reply to settings field + translations

### Chores

- Run php-cs-fixer
- Add phpstan formatter

## [1.0.2]

### Refactor

- Press release date in 24 hour format

## [1.0.1]

### Fix

- Correct version bump

## [1.0.0]

### Features

- Initial release
