# Contributing to bak

Thank you for your interest in contributing to `bak`! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Testing](#testing)
- [Code Style](#code-style)
- [Submitting Changes](#submitting-changes)
- [Project Structure](#project-structure)

## Getting Started

1. Read the [MODERNIZATION_PLAN.md](MODERNIZATION_PLAN.md) to understand the project's direction
2. Check the [NEXT_STEPS.md](NEXT_STEPS.md) for immediate priorities
3. Look at open issues for tasks marked "good first issue" or "help wanted"
4. Join discussions in GitHub Discussions for design questions

## Development Setup

### Prerequisites

- Perl 5.26 or higher
- cpanm (for installing dependencies)
- Git
- A Unix-like environment (Linux, macOS, WSL on Windows)

### Setup Instructions

```bash
# Clone the repository
git clone https://github.com/ih8celery/App-Devel-Delivery.git
cd App-Devel-Delivery

# Install dependencies
cpanm --installdeps .

# Build the project
perl Makefile.PL
make

# Run tests
make test

# Install locally for testing
make install
```

## Making Changes

### Branch Strategy

- `main` or `master` - Stable releases
- `develop` - Active development
- Feature branches - `feature/your-feature-name`
- Bug fixes - `fix/issue-description`
- Modernization work - `modernization/specific-area`

### Before You Start

1. Create a new branch from `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/your-feature-name
   ```

2. Make sure tests pass:
   ```bash
   make test
   ```

### While Developing

1. Write tests for new functionality
2. Update documentation as needed
3. Follow the code style guidelines (see below)
4. Keep commits focused and atomic
5. Write clear commit messages

### Commit Message Format

Use conventional commits format:

```
type(scope): subject

body (optional)

footer (optional)
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Adding or updating tests
- `refactor`: Code refactoring
- `style`: Code style changes (formatting, etc.)
- `chore`: Maintenance tasks

**Examples:**
```
feat(cli): add 'bak describe' command

Implements the describe subcommand to list all files in an archive.

Closes #42

---

fix(package): handle empty directories in Dir type

Previously, empty directories would cause the pack operation to fail.
Now they are properly handled.

---

docs(readme): update installation instructions
```

## Testing

### Running Tests

```bash
# Run all tests
make test

# Run specific test file
prove -v t/00-load.t

# Run with coverage (requires Devel::Cover)
cover -test
```

### Writing Tests

- Place tests in the `t/` directory
- Use Test::More for assertions
- Name test files descriptively: `XX-description.t`
- Include both positive and negative test cases
- Use File::Temp for temporary files/directories

Example test:

```perl
#!/usr/bin/env perl

use strict;
use warnings;
use Test::More tests => 3;
use File::Temp qw/tempdir/;

use_ok('App::Bak::Package::Type::Dir');

my $tmpdir = tempdir(CLEANUP => 1);
my $packager = App::Bak::Package::Type::Dir->new();

ok(defined $packager, 'packager created');
isa_ok($packager, 'App::Bak::Package::Type::Dir');
```

## Code Style

### Perl Best Practices

1. **Always use strict and warnings:**
   ```perl
   use strict;
   use warnings;
   ```

2. **Use modern Perl features:**
   ```perl
   use v5.26;
   use feature qw/say signatures/;
   no warnings qw/experimental::signatures/;
   ```

3. **Formatting:**
   - Indent with 2 spaces (no tabs)
   - Opening brace on same line
   - Space after control keywords
   - No space between function name and parentheses

4. **Example:**
   ```perl
   sub process_file ($self, $filename) {
     my $fh;
     if (open $fh, '<', $filename) {
       while (my $line = <$fh>) {
         say "Processing: $line";
       }
       close $fh;
     }
     else {
       croak "Cannot open $filename: $!";
     }
   }
   ```

### Documentation

1. **POD for all modules:**
   ```perl
   =head1 NAME
   
   App::Bak::Package - Package management for bak
   
   =head1 SYNOPSIS
   
     use App::Bak::Package;
     my $pkg = App::Bak::Package->new();
     $pkg->pack('archive.zip', ['file1.txt', 'file2.txt']);
   
   =head1 DESCRIPTION
   
   This module handles packaging and unpackaging operations.
   
   =head1 METHODS
   
   =head2 new
   
   Creates a new package manager instance.
   
   =cut
   ```

2. **Comments for complex logic:**
   - Explain "why", not "what"
   - Document edge cases
   - Reference issues or tickets for context

### Naming Conventions

- **Modules**: `App::Bak::CamelCase`
- **Subroutines**: `lowercase_with_underscores`
- **Variables**: `$lowercase_with_underscores`
- **Constants**: `$UPPERCASE_WITH_UNDERSCORES`
- **Private methods**: `_leading_underscore`

## Submitting Changes

### Pull Request Process

1. **Update your branch:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout your-branch
   git rebase develop
   ```

2. **Ensure tests pass:**
   ```bash
   make clean
   perl Makefile.PL
   make test
   ```

3. **Push your branch:**
   ```bash
   git push origin your-branch
   ```

4. **Create Pull Request:**
   - Go to GitHub and create a PR
   - Use a clear, descriptive title
   - Reference related issues
   - Fill out the PR template
   - Request review from maintainers

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Fixes #123

## Testing
- [ ] All existing tests pass
- [ ] Added new tests for changes
- [ ] Tested manually

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings
- [ ] CHANGELOG updated (if applicable)
```

### Review Process

1. Maintainers will review your PR
2. Address any feedback or requested changes
3. Once approved, a maintainer will merge
4. Your contribution will be included in the next release

## Project Structure

```
App-Devel-Delivery/
├── bin/                  # Executable scripts
│   └── bak              # Main CLI entry point
├── lib/                 # Perl modules
│   └── App/
│       └── Bak/         # Main application namespace
│           ├── CLI.pm           # CLI controller
│           ├── Archive.pm       # Archive operations
│           ├── Config.pm        # Configuration
│           ├── Package.pm       # Package operations
│           └── Package/
│               ├── Type.pm      # Base package type
│               └── Type/        # Specific implementations
│                   ├── Dir.pm
│                   ├── Zip.pm
│                   ├── Tar.pm
│                   └── ...
├── t/                   # Test files
├── examples/            # Example configurations
├── .github/             # GitHub configuration
│   └── workflows/       # CI/CD workflows
├── Makefile.PL          # Build configuration
├── MANIFEST             # File list
├── README.md            # User documentation
├── MODERNIZATION_PLAN.md # Long-term roadmap
├── NEXT_STEPS.md        # Immediate action items
└── CONTRIBUTING.md      # This file
```

## Getting Help

- **Questions**: Open a GitHub Discussion
- **Bugs**: Open a GitHub Issue with details and reproduction steps
- **Security**: Email maintainers directly (see README)
- **Design Decisions**: Reference MODERNIZATION_PLAN.md or start a Discussion

## Recognition

Contributors will be:
- Listed in the CHANGELOG
- Credited in release notes
- Added to the contributors section (if making multiple contributions)

## Code of Conduct

Be respectful, inclusive, and professional. We're all here to make `bak` better!

---

Thank you for contributing to `bak`! 🎉