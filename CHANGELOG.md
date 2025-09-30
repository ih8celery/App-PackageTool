# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Comprehensive modernization plan (MODERNIZATION_PLAN.md)
- Immediate action items document (NEXT_STEPS.md)
- Contributing guidelines (CONTRIBUTING.md)
- GitHub Actions CI/CD workflow
- This CHANGELOG file

### Changed
- Planning phase for namespace migration from mixed namespaces to unified `App::Bak::*`
- Planning to replace deprecated Module::Build with ExtUtils::MakeMaker

### Fixed
- Documented broken module references (App::Bak::CLI, App::Util::Bak)
- Identified incomplete package type implementations

### Roadmap
See MODERNIZATION_PLAN.md for detailed roadmap including:
- Phase 1: Stabilization (namespace fixes, missing implementations, build system)
- Phase 2: Code Quality (testing, CI/CD, linting)
- Phase 3: Feature Completeness (package types, config management, CLI enhancements)
- Phase 4: Modern Perl Practices (language modernization, error handling)
- Phase 5: Documentation & Polish
- Phase 6: Advanced Features (encryption, remote storage, incremental backups)

## [0.001000] - 2018-XX-XX

### Initial Release
- Basic archive management using YAML specifications
- Support for up/down commands
- Directory-based packaging
- Preliminary support for multiple archive formats
- Command-line interface with options for configuration

### Known Issues
- Incomplete module implementations
- Broken test suite
- Missing subcommands documented in README
- Namespace inconsistencies

---

## Version History Legend

- **Added** - New features
- **Changed** - Changes to existing functionality
- **Deprecated** - Features that will be removed in future versions
- **Removed** - Features that have been removed
- **Fixed** - Bug fixes
- **Security** - Security vulnerability fixes