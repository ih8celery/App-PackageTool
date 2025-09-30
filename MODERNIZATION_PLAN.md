# Modernization Plan for bak (App-Devel-Delivery)

## Executive Summary

This document outlines a comprehensive modernization strategy for the `bak` archive management tool. The project is a Perl-based CLI application that hasn't been actively maintained since 2018. This plan addresses critical technical debt, improves maintainability, and positions the project for future development.

## Current State Analysis

### Strengths
- **Clear Purpose**: Simple YAML-based archive management with intuitive up/down commands
- **Modular Design**: Good separation between CLI, business logic, and package types
- **Flexible**: Supports multiple archive formats (ZIP, TAR, GZIP, BZIP2, directories)

### Critical Issues
1. **Incomplete Implementation**: 
   - Main executable `/bin/bak` references non-existent `App::Bak::CLI` module
   - Test file references `App::Util::Bak` and `App::Util::Bak::Archive` which don't exist
   - Module names inconsistent across codebase (App::Bak vs App::Devel::Delivery vs Project::*)

2. **Naming Inconsistencies**:
   - Repository: `App-Devel-Delivery`
   - Binary: `bak`
   - Modules: Mix of `App::PackageTool`, `Project::Package`, etc.
   - No clear namespace strategy

3. **Outdated Dependencies**:
   - Uses `Mouse` (lightweight Moose alternative) - consider modern OO approaches
   - Uses `Module::Build` (deprecated in favor of `ExtUtils::MakeMaker` or `Dist::Zilla`)
   - Missing dependency declarations for `Archive::Zip`, `File::Copy`, `File::Spec`

4. **Testing**:
   - Only one broken test file
   - No functional tests
   - No CI/CD integration

5. **Documentation**:
   - README is good but incomplete
   - No CHANGELOG
   - No contribution guidelines
   - Inconsistent POD documentation

6. **Code Quality**:
   - Some empty files (Type/Zip.pm)
   - Incomplete implementation of package types
   - No error handling consistency
   - Missing use of `strict` and `warnings` in Type.pm

## Modernization Strategy

### Phase 1: Stabilization (Priority: Critical)

#### 1.1 Fix Namespace and Module Structure
**Effort**: Medium | **Impact**: Critical

- [ ] Decide on unified namespace: Recommend `App::Bak::*`
  - `App::Bak::CLI` - Main CLI interface
  - `App::Bak::Archive` - Archive management logic
  - `App::Bak::Package` - Package operations
  - `App::Bak::Package::Type::*` - Package type implementations
  - `App::Bak::Config` - Configuration handling

- [ ] Rename/consolidate existing modules:
  - `Project::Package` → `App::Bak::Package`
  - `Project::Package::Type` → `App::Bak::Package::Type`
  - `Project::Delivery` → `App::Bak::Archive` or integrate into CLI
  - `App::PackageTool` → `App::Bak::CLI`

- [ ] Update all imports and references

#### 1.2 Complete Missing Implementation
**Effort**: High | **Impact**: Critical

- [ ] Implement `App::Bak::CLI` module referenced by `/bin/bak`
- [ ] Complete empty package type files (Zip.pm, Tar.pm, Gzip.pm, Bzip2.pm)
- [ ] Implement missing subcommands from README:
  - `rm` - delete archive or file
  - `add` - insert file into archive
  - `describe` - show files in archive
  - `edit` - open spec in editor
  - `whereis` - print archive path
  - `new` - create new archive (mentioned in examples)

#### 1.3 Fix Build System
**Effort**: Low | **Impact**: High

- [ ] Replace `Module::Build` with `ExtUtils::MakeMaker` (Makefile.PL)
  - More stable, better maintained
  - Standard Perl toolchain
  
- [ ] OR migrate to `Dist::Zilla` for modern Perl packaging
  - Better for active development
  - Automated version management
  - Plugin ecosystem

- [ ] Fix all dependency declarations:
  ```perl
  requires 'Archive::Zip' => '0';
  requires 'File::Copy' => '0';
  requires 'File::Spec' => '0';
  requires 'YAML::XS' => '0';
  requires 'Mouse' => '2.0';
  requires 'Getopt::Long' => '2.2';
  ```

- [ ] Update META.yml to match actual project structure
- [ ] Update MANIFEST to include all files

### Phase 2: Code Quality (Priority: High)

#### 2.1 Testing Infrastructure
**Effort**: High | **Impact**: High

- [ ] Create comprehensive test suite:
  ```
  t/
    00-load.t          # Module loading
    01-config.t        # Config parsing
    10-package-dir.t   # Directory packaging
    11-package-zip.t   # ZIP packaging
    12-package-tar.t   # TAR packaging
    20-archive-up.t    # Archive creation
    21-archive-down.t  # Archive extraction
    30-cli.t           # CLI interface
    50-integration.t   # End-to-end tests
  ```

- [ ] Add test fixtures and sample YAML specs
- [ ] Aim for >80% code coverage

#### 2.2 CI/CD Setup
**Effort**: Medium | **Impact**: Medium

- [ ] Add GitHub Actions workflows:
  - Test on multiple Perl versions (5.26, 5.30, 5.32, 5.36, 5.40)
  - Test on multiple OS (Linux, macOS, Windows)
  - Run linting (perlcritic)
  - Check test coverage
  - Validate POD documentation

- [ ] Add `.github/workflows/test.yml`
- [ ] Add `.github/workflows/release.yml` for automated releases

#### 2.3 Code Quality Tools
**Effort**: Medium | **Impact**: Medium

- [ ] Add `.perlcriticrc` configuration (medium severity)
- [ ] Run and fix `perlcritic` warnings
- [ ] Add `.perltidyrc` for consistent formatting
- [ ] Format entire codebase with `perltidy`
- [ ] Add pre-commit hooks for formatting

### Phase 3: Feature Completeness (Priority: Medium)

#### 3.1 Complete Package Type Implementations
**Effort**: High | **Impact**: High

- [ ] Implement `Type::Zip.pm` (currently empty)
- [ ] Implement `Type::Tar.pm`
- [ ] Implement `Type::Gzip.pm`
- [ ] Implement `Type::Bzip2.pm`
- [ ] Add support for modern formats:
  - `.tar.gz` (most common)
  - `.tar.bz2`
  - `.tar.xz`
  - `.7z` (if Archive::7z available)

#### 3.2 Configuration Management
**Effort**: Medium | **Impact**: Medium

- [ ] Implement config file discovery:
  - `$HOME/.config/bak/config.yml` (XDG Base Directory)
  - `$HOME/.bak/config.yml`
  - `$BAK_CONFIG` environment variable
  - Project-local `.bak.yml`

- [ ] Support multiple registries/specs
- [ ] Global and per-archive configurations

#### 3.3 Enhanced CLI Features
**Effort**: Medium | **Impact**: Low

- [ ] Improve help system with examples
- [ ] Add `--dry-run` mode (currently `--fake`)
- [ ] Add `--force` flag for overwriting
- [ ] Add `--quiet` flag
- [ ] Better error messages with suggestions
- [ ] Add shell completions (bash, zsh, fish)

### Phase 4: Modern Perl Practices (Priority: Low)

#### 4.1 Language Modernization
**Effort**: Medium | **Impact**: Low

- [ ] Consider replacing Mouse with:
  - Core Perl OO (if simple enough)
  - Moo (lightweight, production-ready)
  - Moose (full-featured)
  - Object::Pad (experimental, future Perl)

- [ ] Use modern Perl features:
  - `use v5.26;` or higher
  - Postfix dereferencing
  - Subroutine signatures
  - `say` instead of `print`

- [ ] Replace `confess` with proper error objects

#### 4.2 Error Handling
**Effort**: Medium | **Impact**: Medium

- [ ] Implement consistent error handling strategy
- [ ] Use Try::Tiny or Feature::Try for exception handling
- [ ] Create custom exception classes
- [ ] Validate user input thoroughly
- [ ] Provide actionable error messages

### Phase 5: Documentation & Polish (Priority: Medium)

#### 5.1 Documentation
**Effort**: Medium | **Impact**: High

- [ ] Complete POD for all modules
- [ ] Add examples directory with sample specs
- [ ] Create CHANGELOG.md
- [ ] Add CONTRIBUTING.md
- [ ] Add CODE_OF_CONDUCT.md
- [ ] Expand README with:
  - Installation instructions
  - Configuration examples
  - Common use cases
  - Troubleshooting
  - Comparison with alternatives (tar, rsync, etc.)

#### 5.2 User Experience
**Effort**: Low | **Impact**: Medium

- [ ] Add progress bars for large archives
- [ ] Add colored output (if terminal supports it)
- [ ] Better validation of YAML specs with helpful errors
- [ ] Add `bak init` command to generate starter config
- [ ] Add `bak doctor` command to verify setup

### Phase 6: Advanced Features (Priority: Low, Future)

#### 6.1 Enhanced Functionality
**Effort**: High | **Impact**: Low

- [ ] Incremental backups
- [ ] Archive encryption support
- [ ] Compression level options
- [ ] Archive verification/checksums
- [ ] Remote storage support (S3, SFTP, etc.)
- [ ] Hooks for pre/post operations
- [ ] Template system for common archive patterns

#### 6.2 Performance
**Effort**: Medium | **Impact**: Low

- [ ] Parallel archive operations
- [ ] Streaming for large files
- [ ] Optimize file copying
- [ ] Add caching for archive metadata

## Implementation Roadmap

### Sprint 1 (Week 1-2): Critical Fixes
- Fix namespace and module structure
- Implement missing CLI module
- Get basic `up` and `down` commands working
- Update build system
- Fix dependencies

### Sprint 2 (Week 3-4): Testing & Stability
- Create test suite
- Fix bugs discovered during testing
- Complete at least Dir and Zip package types
- Set up CI/CD

### Sprint 3 (Week 5-6): Feature Completion
- Implement all subcommands (rm, add, describe, edit, whereis)
- Complete all package type implementations
- Improve error handling

### Sprint 4 (Week 7-8): Polish & Documentation
- Complete documentation
- Add examples
- Improve CLI UX
- Create CHANGELOG
- Prepare for v1.0.0 release

## Success Metrics

1. **Functionality**: All commands from README work as documented
2. **Quality**: Test coverage >80%
3. **Reliability**: CI passes on all supported platforms
4. **Usability**: Clear documentation with examples
5. **Maintainability**: Consistent code style, clear module structure

## Breaking Changes & Migration

### For Users
- Config file location may change (use `BAK_CONFIG` env var during transition)
- Archive spec format should remain compatible
- CLI interface should remain the same (except for fixes)

### For Developers
- Complete module namespace change
- Build system change (Module::Build → ExtUtils::MakeMaker)
- May need to reinstall from CPAN/GitHub

## Conclusion

This modernization plan transforms `bak` from an incomplete prototype into a production-ready archive management tool. The phased approach allows for incremental progress while maintaining focus on critical issues first. The project has good bones—it just needs completion, testing, and polish to realize its potential as a YAML-driven alternative to tar and other archive tools.

**Recommended Next Step**: Begin with Phase 1.1 (namespace unification) and Phase 1.2 (complete missing implementations), as these are blockers for any other progress.