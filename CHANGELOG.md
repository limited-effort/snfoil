# Changelog

All notable changes to this project are documented in this file. Entries for
releases before this file was maintained were reconstructed from the diffs
between the gems published on RubyGems.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Require Ruby 3.3 or newer (previously 3.0).

## [1.1.2] - 2025-04-23

### Changed

- Require Ruby 3.0 or newer (previously 2.6).

## [1.1.1] - 2022-11-15

### Fixed

- `ShowContext` and `DestroyContext` now load the record during `setup_show` / `setup_destroy`
  instead of `before_show` / `before_change`, so the record is available to the policy when
  authorizing.

## [1.1.0] - 2022-10-05

### Added

- `SnFoil::AuthorizationError`, raised when a policy denies an action.
- `before_build` interval. Attributes from `params` are now assigned in `before_build`.
- `BuildContext` can load an existing record when given an `id`.
- A `:scope` option can be passed to override the default policy scope.

### Changed

- **Breaking:** `authorize` raises `SnFoil::AuthorizationError` instead of returning `false`.
- **Breaking:** Policy scopes are initialized as `Scope.new(entity, scope)` to match Pundit, and
  `#scope` no longer takes arguments.
- **Breaking:** Hooks and `*_action` methods receive options as keyword arguments (`**options`).
- **Breaking:** `#build` returns the options hash instead of the built object.
- `UpdateContext` now includes `BuildContext` and runs the `setup_build` and `before_build` intervals.
- Require `snfoil-context`, `snfoil-policy`, and `snfoil-searcher` 1.1.0 or newer.

## [1.0.1] - 2022-08-08

### Changed

- Require Ruby 2.6 or newer (previously 2.7).
- Allow any 1.x of `snfoil-context`, `snfoil-policy`, and `snfoil-searcher` from 1.0.1.

### Fixed

- `#scope` no longer passes options to the policy scope, which Pundit scopes do not accept.

## [1.0.0] - 2022-05-18

### Changed

- **Breaking:** Rewritten on top of the new standalone gems. Contexts, policies, and searchers now
  come from [`snfoil-context`](https://github.com/limited-effort/snfoil-context),
  [`snfoil-policy`](https://github.com/limited-effort/snfoil-policy), and
  [`snfoil-searcher`](https://github.com/limited-effort/snfoil-searcher). This gem adds the CRUD
  contexts on top.
- **Breaking:** The entry point is now `require 'snfoil'` (previously `sn_foil`), and the CRUD
  contexts moved from `SnFoil::Contexts::*` to `SnFoil::CRUD::*`. Use `SnFoil::CRUD::Context` to
  include all of them.
- **Breaking:** Hooks use `snfoil-context` intervals (`setup`, `setup_<action>`, `before_<action>`,
  `after_<action>_success`, `after_<action>_failure`, `after_<action>`). The class-level
  shortcuts (`.create(params:, entity:)`, etc.) were removed.
- Require Ruby 2.7 or newer.

## [0.9.1] - 2026-07-06

Maintenance release of the 0.x line, published after 1.x.

### Changed

- Require Ruby 3.0 or newer (previously 2.5).

## [0.9.0] - 2023-02-20

Built from the 0.8.3 code, so it does not include the changes from 0.8.4 and 0.8.5.

### Fixed

- Ruby 3 compatibility: hook blocks receive options as keyword arguments, and
  `BaseAdapter#new` accepts positional arguments.

### Removed

- Options are no longer passed to policies (added in 0.8.4).
- `require 'pundit'` from the setup context (added in 0.8.5).

## [0.8.5] - 2021-09-19

### Fixed

- Require `pundit` in the setup context.

## [0.8.4] - 2021-09-17

### Changed

- Policies are initialized with the context options (`policy.new(entity, record, options: options)`).

## [0.8.3] - 2021-08-12

### Changed

- Require activesupport 5.2.6 or newer (previously 5.2.4.3).
- `BaseAdapter#is_a?` replaces the ActiveRecord adapter's override.

## [0.8.2] - 2021-07-28

### Added

- `BaseAdapter#is_a?` and `BaseAdapter#klass`.

## [0.8.1] - 2021-06-01

### Changed

- Require Ruby 2.5 or newer.
- `ActiveRecord` adapter `#is_a?` uses `instance_of?`.

## [0.8.0] - 2021-03-08

### Added

- `Searcher.booleans` to declare which params are cast to booleans. `'true'`/`'1'` become
  `true` and `'false'`/`'0'` become `false`.

### Changed

- **Breaking:** Only params declared with `booleans` are cast to booleans. Previously every
  `'true'`/`'false'` param was cast.

## [0.7.0] - 2020-07-27

### Added

- `setup_build` hooks. `#build` authorizes when an `:authorize` option is passed.
- An `:authorize` option to override the policy action checked by create, update, and destroy.

### Changed

- **Breaking:** Generic hooks run before action-specific ones (for example `setup` before
  `setup_create`, and `before_change` before `before_create`).
- `CreateContext` is built on `BuildContext`.
- `#build` assigns `params` through `attributes=` instead of passing them to `new`.

### Removed

- The warning logged when using `#build`.

## [0.6] - 2020-07-22

### Changed

- Create, update, and destroy unwrap the object before running the `after_*` hooks.

## [0.5.5] - 2020-07-21

### Added

- `ActiveRecord` adapter `#is_a?` compares against the wrapped model's class.

## [0.5.4] - 2020-07-01

### Fixed

- The ORM adapters are now required by `sn_foil`.
- Adapter `new` and `attributes=` take a hash of attributes.

## [0.5.3] - 2020-06-30

### Security

- Require activesupport 5.2.4.3 or newer (previously 5.1), which fixes CVE-2020-8165.

## [0.5.0] - 2020-04-16

### Changed

- **Breaking:** Renamed `user` to `entity`. Contexts are initialized with `new(entity)`, class
  methods take `entity:` instead of `user:`, and `#user` is now `#entity`.

## [0.4.3] - 2020-03-12

### Changed

- Searcher `setup` and `filter` blocks run in the searcher's instance (`instance_exec`).

## [0.4.2] - 2020-03-04

### Fixed

- `#index` no longer requires `params:`, and passes the params hash straight to the searcher.

## [0.4.1] - 2020-03-04

- No code changes.

## [0.4.0] - 2020-03-04

### Added

- `setup`, `setup_change`, `setup_index`, `setup_show`, `setup_create`, `setup_update`, and
  `setup_destroy` hooks.
- `#index` authorizes with `index?`.
- Policies expose the context options through `options`.

### Changed

- **Breaking:** Policies are initialized as `new(entity, record, options = {})`, the same
  argument order as Pundit.

### Fixed

- The gem includes `lib/sn_foil.rb` and `lib/sn_foil/version.rb` again.

## [0.3.0] - 2020-02-18

### Added

- Policies accept an `options` argument and define `associate?` (defaults to `false`).

### Changed

- **Breaking:** Renamed the context modules from `SnFoil::Contexts::*ContextConcern` to
  `SnFoil::Contexts::*Context`.
- **Breaking:** `authorize` raises `Pundit::NotAuthorizedError` when the policy denies the action.
- Hook blocks run in the context's instance (`instance_exec`).

### Known issues

- The published gem is missing `lib/sn_foil.rb` and `lib/sn_foil/version.rb`. Fixed in 0.4.0.

## [0.1.0] - 2020-02-05

- Initial release.
