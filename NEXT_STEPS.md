# Next Steps - Immediate Action Items

This document outlines the specific, actionable steps to begin modernizing the `bak` project. These are the highest priority items from the full modernization plan.

## 🚨 Critical Path: Week 1-2

### Step 1: Audit and Document Current State (Day 1)
**Owner**: Development Team  
**Duration**: 4 hours

- [x] Inventory all existing modules and their relationships
- [x] Document broken dependencies and missing modules
- [x] List all incomplete implementations
- [x] Create modernization plan document

### Step 2: Fix Namespace Structure (Day 1-2)
**Owner**: Lead Developer  
**Duration**: 1 day

**Goal**: Establish unified `App::Bak::*` namespace

#### Actions:
1. Create new module structure:
   ```
   lib/App/Bak/
     CLI.pm           # Main CLI controller (from App::PackageTool)
     Archive.pm       # Archive operations (from Project::Delivery)
     Config.pm        # Configuration management (new)
     Package.pm       # Package operations (from Project::Package)
     Package/
       Type.pm        # Base class
       Type/
         Dir.pm       # Directory packaging
         Zip.pm       # ZIP packaging
         Tar.pm       # TAR packaging
         Gzip.pm      # GZIP packaging
         Bzip2.pm     # BZIP2 packaging
   ```

2. Create migration script to rename modules:
   ```bash
   # Backup old modules
   git checkout -b namespace-migration
   
   # Create new directory structure
   mkdir -p lib/App/Bak/Package/Type
   
   # Move and update modules (done incrementally with tests)
   ```

3. Update each module's package declaration and imports

4. Update `/bin/bak` to use new namespace

### Step 3: Implement Core CLI Module (Day 3-4)
**Owner**: CLI Developer  
**Duration**: 2 days

**Goal**: Create working `App::Bak::CLI` module that `/bin/bak` expects

#### File: `lib/App/Bak/CLI.pm`

Implement based on README documentation with these commands:
- `up` - Update archive from sources
- `down` - Send archive files to destinations
- `rm` - Delete archive or file
- `add` - Insert file into archive
- `describe` - Show files in archive
- `edit` - Edit archive spec
- `whereis` - Print archive path
- `new` - Create new archive

Reference existing `App::PackageTool` for structure.

### Step 4: Replace Build System (Day 4)
**Owner**: Build Engineer  
**Duration**: 4 hours

**Goal**: Replace deprecated Module::Build with ExtUtils::MakeMaker

#### Actions:
1. Create `Makefile.PL`:
   ```perl
   use ExtUtils::MakeMaker;
   
   WriteMakefile(
     NAME           => 'App::Bak',
     VERSION_FROM   => 'lib/App/Bak/CLI.pm',
     ABSTRACT_FROM  => 'lib/App/Bak/CLI.pm',
     AUTHOR         => 'Adam Marshall',
     LICENSE        => 'mit',
     MIN_PERL_VERSION => '5.026',
     PREREQ_PM      => {
       'Archive::Zip'    => 0,
       'Carp'            => 0,
       'Cwd'             => 0,
       'File::Copy'      => 0,
       'File::Spec'      => 0,
       'Getopt::Long'    => '2.2',
       'Mouse'           => '2.0',
       'YAML::XS'        => 0,
     },
     TEST_REQUIRES  => {
       'Test::More'      => '0.98',
       'File::Temp'      => 0,
     },
     EXE_FILES      => ['bin/bak'],
     META_MERGE     => {
       resources => {
         repository => 'https://github.com/ih8celery/App-Devel-Delivery',
         bugtracker => 'https://github.com/ih8celery/App-Devel-Delivery/issues',
       },
     },
   );
   ```

2. Update MANIFEST:
   ```
   Makefile.PL
   MANIFEST
   README.md
   MODERNIZATION_PLAN.md
   NEXT_STEPS.md
   bin/bak
   lib/App/Bak/CLI.pm
   lib/App/Bak/Archive.pm
   lib/App/Bak/Package.pm
   lib/App/Bak/Package/Type.pm
   lib/App/Bak/Package/Type/Dir.pm
   lib/App/Bak/Package/Type/Zip.pm
   lib/App/Bak/Package/Type/Tar.pm
   lib/App/Bak/Package/Type/Gzip.pm
   lib/App/Bak/Package/Type/Bzip2.pm
   t/00-load.t
   t/01-dir-package.t
   ```

3. Test build process:
   ```bash
   perl Makefile.PL
   make
   make test
   make install
   ```

### Step 5: Create Basic Test Suite (Day 5-7)
**Owner**: QA Developer  
**Duration**: 2-3 days

**Goal**: Establish working test infrastructure

#### Priority Tests:

1. **t/00-load.t** - Module loading
   ```perl
   use Test::More tests => 5;
   
   use_ok('App::Bak::CLI');
   use_ok('App::Bak::Package');
   use_ok('App::Bak::Package::Type');
   use_ok('App::Bak::Package::Type::Dir');
   use_ok('App::Bak::Package::Type::Zip');
   ```

2. **t/01-dir-package.t** - Directory packaging
   - Create temp directory
   - Add files
   - Package with Dir type
   - Unpackage and verify
   - Cleanup

3. **t/02-zip-package.t** - ZIP packaging
   - Similar to Dir test
   - Use Archive::Zip

4. **t/10-config.t** - YAML spec parsing
   - Test valid specs
   - Test invalid specs
   - Test error handling

5. **t/20-cli-basic.t** - Basic CLI operations
   - Test help output
   - Test version
   - Test invalid commands

### Step 6: Complete Package Type Implementations (Day 8-10)
**Owner**: Backend Developer  
**Duration**: 3 days

**Goal**: Implement all empty package type modules

#### Priority Order:
1. **Type::Zip.pm** (currently empty) - Most commonly used
2. **Type::Tar.pm** - Standard Unix format
3. **Type::Gzip.pm** - Single file compression
4. **Type::Bzip2.pm** - Single file compression

Each should implement:
- `match()` - Detect if file matches this type
- `pack()` - Create archive
- `unpack()` - Extract archive

Reference `Type::Dir.pm` for structure.

### Step 7: Setup CI/CD (Day 10)
**Owner**: DevOps Engineer  
**Duration**: 4 hours

**Goal**: Automated testing on every commit

#### File: `.github/workflows/test.yml`
```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest]
        perl: ['5.26', '5.30', '5.32', '5.36', '5.40']
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Perl
        uses: shogo82148/actions-setup-perl@v1
        with:
          perl-version: ${{ matrix.perl }}
      
      - name: Install dependencies
        run: |
          cpanm --notest --installdeps .
      
      - name: Run tests
        run: |
          perl Makefile.PL
          make
          make test
```

### Step 8: Update Documentation (Day 11-12)
**Owner**: Technical Writer  
**Duration**: 1-2 days

**Goal**: Accurate, complete documentation

#### Updates Needed:

1. **README.md**:
   - Add installation section
   - Add "Getting Started" tutorial
   - Fix any outdated information
   - Add badges (CI status, version, license)

2. **CHANGELOG.md** (new):
   ```markdown
   # Changelog
   
   ## [Unreleased]
   ### Changed
   - Migrated to App::Bak namespace
   - Replaced Module::Build with ExtUtils::MakeMaker
   - Fixed all broken module references
   
   ### Added
   - Comprehensive test suite
   - CI/CD with GitHub Actions
   - Complete package type implementations
   
   ## [0.001000] - 2018-XX-XX
   - Initial release
   ```

3. **POD Documentation**:
   - Add POD to all modules
   - Document all public methods
   - Add usage examples

### Step 9: Integration Testing (Day 13-14)
**Owner**: QA Team  
**Duration**: 2 days

**Goal**: Verify end-to-end functionality

#### Test Scenarios:
1. Create new archive with `bak new`
2. Add files with `bak add`
3. Update archive with `bak up`
4. Extract with `bak down`
5. List contents with `bak describe`
6. Edit spec with `bak edit`
7. Remove files with `bak rm`

Test with all package types (Dir, Zip, Tar, etc.)

### Step 10: Release v0.5.0 (Day 14)
**Owner**: Release Manager  
**Duration**: 2 hours

**Goal**: First stable release with core functionality

#### Release Checklist:
- [ ] All critical tests pass
- [ ] CI/CD is green
- [ ] Documentation is complete
- [ ] CHANGELOG is updated
- [ ] Version numbers are bumped
- [ ] Git tag created
- [ ] GitHub release notes published
- [ ] (Optional) Upload to CPAN

## 📋 Decision Points

### Decision 1: OO Framework
**When**: Day 2  
**Options**: 
- Keep Mouse (minimal change)
- Switch to Moo (modern, lightweight)
- Switch to Moose (full-featured)
- Use core Perl OO (no deps)

**Recommendation**: Keep Mouse for now, evaluate Moo in Phase 4

### Decision 2: Archive Library
**When**: Day 8  
**Options**:
- Use Archive::Tar (core module)
- Use Archive::Zip (current dependency)
- Use Archive::Extract (unified interface)
- Shell out to system tar/zip

**Recommendation**: Use Archive::Tar and Archive::Zip for best compatibility

### Decision 3: Configuration Format
**When**: Day 3  
**Options**:
- Keep YAML (current)
- Support TOML (modern)
- Support JSON (universal)
- Support multiple formats

**Recommendation**: Keep YAML, consider adding JSON support later

## 🎯 Success Criteria for Week 1-2

At the end of two weeks, the project should have:

1. ✅ Unified namespace (`App::Bak::*`)
2. ✅ Working CLI that matches README documentation
3. ✅ All package types implemented (at minimum Dir and Zip)
4. ✅ Test suite with >50% coverage
5. ✅ CI/CD pipeline operational
6. ✅ Modern build system (Makefile.PL)
7. ✅ Updated documentation
8. ✅ All tests passing
9. ✅ Basic end-to-end workflow functional

## 📞 Support and Questions

- Create GitHub issues for bugs
- Use discussions for design questions
- Reference MODERNIZATION_PLAN.md for long-term vision
- Update this document as steps are completed

## 🔄 Review and Retrospective

After completing these next steps:
1. Review what worked well
2. Identify blockers and challenges
3. Adjust timeline for Phase 2
4. Celebrate the progress! 🎉

---

**Last Updated**: 2025-09-30  
**Status**: Ready to begin  
**Next Review**: After Step 5 completion