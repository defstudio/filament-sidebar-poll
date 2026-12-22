# Changelog

All notable changes to `filament-sidebar-poll` will be documented in this file.

## Unreleased

## [1.0.2](https://github.com/defstudio/filament-sidebar-poll/releases/tag/1.0.2) - 2026-12-22

- Add versioned documentation with installation, configuration, a navigation badge quickstart, and troubleshooting.
- Fix minute-based polling intervals on early Livewire 4 releases.
- Restore compatibility with the plugin class name used in 1.0.0.
- Test against Laravel 12 and 13, and remove an unused development dependency that blocked PHP 8.2.
- Refresh the Composer lockfile and enforce LF line endings for PHP files on Windows checkouts.
- Prepare the Filament plugin directory listing and fix the release changelog workflow.

## [1.0.1](https://github.com/defstudio/filament-sidebar-poll/releases/tag/1.0.1) - 2026-11-02

- Add validated global and per-panel polling intervals through `SidebarPoll`.
- Add Livewire integration tests for rendering and dynamic navigation badges.
- Remove unused package scaffolding and document installation and production usage.

## [1.0.0](https://github.com/defstudio/filament-sidebar-poll/releases/tag/1.0.0) - 2026-11-02

- Add sidebar polling for Filament 5 with a 10-second interval.
