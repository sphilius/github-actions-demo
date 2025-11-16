# CLAUDE.md - AI Assistant Guide

**Repository:** github-actions-demo
**Last Updated:** 2025-11-16
**Purpose:** Educational demonstration of GitHub Actions CI/CD workflows

---

## Quick Start for AI Assistants

This repository is a **learning project** focused on demonstrating GitHub Actions CI/CD pipelines across multiple cloud platforms. The codebase is intentionally simple (basic Python functions) to keep the focus on the CI/CD workflows rather than complex application logic.

### Key Facts
- **Language:** Python (currently 3.6-3.7, needs upgrade to 3.11+)
- **Testing:** pytest with coverage
- **Linting:** pylint
- **Formatting:** black
- **CI/CD:** GitHub Actions (4 workflows)
- **Build Tool:** GNU Make

---

## Repository Structure

```
github-actions-demo/
├── .github/
│   └── workflows/
│       ├── main.yml          # "Azure" Python 3.6 workflow
│       ├── aws.yml           # AWS Python 3.6 workflow (INCOMPLETE)
│       ├── gcp.yml           # GCP Python 3.7 workflow
│       └── aws-linux2.yml    # Amazon Linux 2 workflow (BROKEN)
├── .gitignore                # Standard Python gitignore
├── Makefile                  # Build automation
├── README.md                 # User-facing documentation
├── hello.py                  # Main application code
├── test_hello.py             # Pytest unit tests
├── requirements.txt          # Base Python dependencies
├── requirements-aws.txt      # AWS-specific dependencies
├── requirements-gcp.txt      # GCP-specific dependencies
├── amazon-linux.txt          # Amazon Linux 2 dependencies
├── CLAUDE.md                 # This file - AI assistant guide
└── UPDATES.md               # Status report and roadmap
```

---

## Codebase Architecture

### Application Layer
**hello.py** (8 lines)
- `add(x, y)` - Simple addition function with docstring
- `print(add(1, 1))` - Example usage at module level

**test_hello.py** (6 lines)
- `test_add()` - Single unit test verifying 1+1=2

### Build & Automation
**Makefile** (24 lines)
- `make install` - Install base dependencies from requirements.txt
- `make install-gcp` - Install GCP-specific dependencies
- `make install-aws` - Install AWS-specific dependencies
- `make install-amazon-linux` - Install Amazon Linux 2 dependencies
- `make lint` - Run pylint (with R,C warnings disabled)
- `make format` - Run black formatter on all .py files
- `make test` - Run pytest with verbose output and coverage

### CI/CD Workflows

#### 1. main.yml - "Azure Python 3.6"
```yaml
Trigger: On every push
Runner: ubuntu-latest
Python: 3.6 (EOL)
Steps: checkout → setup python → install → lint → test
Status: ⚠️ Works but uses EOL Python
```

#### 2. aws.yml - "AWS 3.6"
```yaml
Trigger: On every push
Runner: ubuntu-latest
Python: 3.6 (EOL)
Steps: checkout → setup python → install-aws
Status: ❌ INCOMPLETE - missing lint/test steps
```

#### 3. gcp.yml - "GCP Python 3.7"
```yaml
Trigger: On every push
Runner: ubuntu-latest
Python: 3.7 (EOL)
Steps: checkout → setup python → install-gcp → lint → test → format
Status: ⚠️ Works but uses EOL Python
```

#### 4. aws-linux2.yml - "AWS Amazon Linux 2"
```yaml
Trigger: On every push
Runner: amazonlinux (INVALID!)
Python: 3.7.9 (EOL)
Steps: checkout → setup python → install-amazon-linux → lint → test → format
Status: ❌ BROKEN - invalid runner, will not execute
```

---

## Development Workflows

### Local Development Setup

```bash
# Create virtual environment
python3 -m venv ~/.github-actions-demo

# Activate virtual environment
source ~/.github-actions-demo/bin/activate

# Install dependencies
make install

# Run tests
make test

# Run linter
make lint

# Format code
make format
```

### Making Changes

1. **Create feature branch** (if not already on one)
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make code changes** to hello.py or test_hello.py

3. **Run quality checks**
   ```bash
   make lint    # Check code quality
   make test    # Verify tests pass
   make format  # Auto-format code
   ```

4. **Commit with descriptive message**
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

5. **Push to remote**
   ```bash
   git push -u origin branch-name
   ```

### Workflow Modification Process

When updating GitHub Actions workflows:

1. **Understand the runner environment**
   - Valid runners: ubuntu-latest, ubuntu-22.04, ubuntu-20.04, windows-latest, macos-latest
   - Custom runners require self-hosted setup

2. **Use modern action versions**
   - `actions/checkout@v4` (not v2)
   - `actions/setup-python@v5` (not v1)

3. **Test Python version support**
   - Check if the version is available on GitHub Actions
   - Verify dependencies are compatible

4. **Validate YAML syntax**
   ```bash
   # Use yamllint or online validators
   yamllint .github/workflows/*.yml
   ```

5. **Test locally with act** (if possible)
   ```bash
   # Install act: https://github.com/nektos/act
   act -l                    # List workflows
   act push                  # Test push trigger workflows
   act -j build              # Test specific job
   ```

---

## Key Conventions

### Code Style
- **Formatting:** Black (default settings)
- **Linting:** Pylint with R (refactor) and C (convention) warnings disabled
- **Docstrings:** Required for functions (Google style preferred)
- **Line Length:** Black default (88 characters)

### Testing Conventions
- **Framework:** pytest
- **Coverage:** pytest-cov plugin
- **Test Files:** `test_*.py` pattern
- **Test Functions:** `test_*` naming
- **Assertions:** Use `assert` statements
- **Coverage Target:** Aim for high coverage (currently minimal)

### Git Conventions
- **Branch Naming:**
  - Feature branches: `feature/description`
  - Bug fixes: `fix/description`
  - Claude branches: `claude/task-id`
- **Commit Messages:** Descriptive present tense ("Add feature" not "Added feature")
- **Workflow:** Branch → Develop → Commit → Push → PR

### Makefile Conventions
- **Target Names:** Lowercase, hyphenated
- **Cloud-Specific Targets:** Suffixed with cloud name (e.g., `install-aws`)
- **Default Target:** First target in file (currently `install`)
- **Phony Targets:** Should be declared but currently aren't

---

## Known Issues & Gotchas

### Critical Issues

1. **aws-linux2.yml Uses Invalid Runner**
   - Problem: `runs-on: amazonlinux` is not a valid GitHub-hosted runner
   - Impact: Workflow will fail immediately and never execute
   - Solution: Change to `ubuntu-latest` or use Docker container
   - File: .github/workflows/aws-linux2.yml:5

2. **All Python Versions Are EOL**
   - Python 3.6: EOL December 2021
   - Python 3.7: EOL June 2023
   - Impact: No security updates, GitHub Actions may drop support
   - Solution: Upgrade to Python 3.11 or 3.12

3. **Deprecated GitHub Actions Versions**
   - `actions/checkout@v2` should be `@v4`
   - `actions/setup-python@v1` should be `@v5`
   - Impact: May stop working as GitHub deprecates old versions
   - Solution: Update all workflow files

### Medium Issues

4. **aws.yml Is Incomplete**
   - Only runs `make install-aws`
   - Missing lint, test, format steps
   - Not actually validating code quality

5. **No Dependency Pinning**
   - Requirements files don't specify versions
   - Can lead to inconsistent builds across time
   - Should use exact versions or version ranges

6. **Misleading Workflow Names**
   - main.yml is named "Azure Python 3.6" but doesn't use Azure-specific features
   - Just runs on ubuntu-latest like other workflows
   - Names should reflect actual functionality

### Minor Issues

7. **Limited Test Coverage**
   - Only one test function testing a trivial operation
   - No edge cases (negatives, zeros, floats, large numbers)
   - No error condition testing

8. **Makefile Missing Best Practices**
   - No `.PHONY` declarations
   - No `help` target
   - No `clean` target
   - No error handling

---

## Common Tasks for AI Assistants

### Task: Fix the aws-linux2.yml Workflow

**Problem:** Uses invalid `runs-on: amazonlinux`

**Solution:**
```yaml
# Change line 5 in .github/workflows/aws-linux2.yml
runs-on: ubuntu-latest  # Changed from: runs-on: amazonlinux
```

**Alternative:** If Amazon Linux 2 testing is truly needed:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: amazonlinux:2
    steps:
      # ... rest of workflow
```

### Task: Update Python Versions

**Current:** Python 3.6 and 3.7 (both EOL)
**Target:** Python 3.11 or 3.12

**Steps:**
1. Update workflow files:
   ```yaml
   - name: Set up Python 3.12
     uses: actions/setup-python@v5
     with:
       python-version: 3.12
   ```

2. Test locally with new Python version
3. Update any incompatible dependencies
4. Update README.md documentation

### Task: Complete the aws.yml Workflow

**Add missing steps:**
```yaml
- name: Lint
  run: |
    make lint
- name: Test
  run: |
    make test
```

### Task: Consolidate Workflows Using Matrix

**Replace 4 separate workflows with one:**
```yaml
name: Multi-Cloud CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
        cloud: [aws, gcp, azure]
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: make install-${{ matrix.cloud }}
      - name: Lint
        run: make lint
      - name: Test
        run: make test
```

### Task: Add Comprehensive Tests

**Expand test_hello.py:**
```python
import pytest
from hello import add

def test_add_positive_numbers():
    assert add(1, 1) == 2
    assert add(5, 7) == 12

def test_add_negative_numbers():
    assert add(-1, -1) == -2
    assert add(-5, 3) == -2

def test_add_zero():
    assert add(0, 0) == 0
    assert add(5, 0) == 5

def test_add_floats():
    assert add(1.5, 2.5) == 4.0

@pytest.mark.parametrize("x,y,expected", [
    (1, 1, 2),
    (10, 20, 30),
    (-5, 5, 0),
    (100, 200, 300),
])
def test_add_parametrized(x, y, expected):
    assert add(x, y) == expected
```

### Task: Pin Dependencies

**Update requirements.txt:**
```txt
pytest==7.4.3
click==8.1.7
pylint==3.0.3
pytest-cov==4.1.0
```

**Or migrate to pyproject.toml:**
```toml
[project]
name = "github-actions-demo"
version = "0.1.0"
dependencies = [
    "pytest>=7.4.3",
    "click>=8.1.7",
    "pylint>=3.0.3",
    "pytest-cov>=4.1.0",
]
```

### Task: Add .PHONY to Makefile

**Add at top of Makefile:**
```makefile
.PHONY: install install-gcp install-aws install-amazon-linux lint format test clean help

# Then add new targets:
clean:
	rm -rf __pycache__ .pytest_cache .coverage htmlcov *.pyc

help:
	@echo "Available targets:"
	@echo "  install              - Install base dependencies"
	@echo "  install-gcp          - Install GCP dependencies"
	@echo "  install-aws          - Install AWS dependencies"
	@echo "  install-amazon-linux - Install Amazon Linux dependencies"
	@echo "  lint                 - Run pylint"
	@echo "  format               - Run black formatter"
	@echo "  test                 - Run pytest with coverage"
	@echo "  clean                - Remove cache files"
```

---

## File-Specific Notes

### hello.py:7
```python
print(add(1, 1))  # Module-level execution
```
This runs every time the module is imported. Consider wrapping in `if __name__ == "__main__":` block.

### Makefile:17
```makefile
lint:
	pylint --disable=R,C hello.py
```
Disables refactoring and convention warnings. Consider enabling for better code quality.

### requirements-aws.txt
Only contains `pytest`. Likely incomplete - should match requirements.txt for consistency.

---

## Dependencies

### Core Dependencies (requirements.txt)
- **pytest** - Testing framework
- **click** - CLI framework (not currently used)
- **pylint** - Code linting
- **pytest-cov** - Coverage reporting

### GCP-Specific (requirements-gcp.txt)
- All core dependencies plus:
- **black** - Code formatter

### AWS-Specific (requirements-aws.txt)
- **pytest** only (likely incomplete)

### Amazon Linux (amazon-linux.txt)
- All GCP dependencies (identical to requirements-gcp.txt)

### Missing Dependencies
- **boto3** - AWS SDK (would make sense for aws.yml)
- **google-cloud-*** - GCP SDKs (would make sense for gcp.yml)
- **azure-*** - Azure SDKs (would make sense for main.yml)

---

## Testing Guidelines

### Running Tests
```bash
# Run all tests
make test

# Run specific test
pytest test_hello.py::test_add -v

# Run with coverage report
pytest --cov=hello --cov-report=html

# Run with verbose output
pytest -vv
```

### Writing New Tests
1. Create test file: `test_<module>.py`
2. Import function to test: `from module import function`
3. Define test function: `def test_<functionality>():`
4. Write assertions: `assert expected == actual`
5. Run tests: `make test`

### Coverage Expectations
- Current: ~100% (but only 1 function with 1 test)
- Target: Maintain 100% with meaningful tests
- Command: `pytest --cov=hello --cov-report=term-missing`

---

## CI/CD Pipeline Details

### Trigger Events
All workflows trigger on: `on: [push]`
- Every push to any branch triggers all 4 workflows
- No pull request triggers configured
- No scheduled runs
- No manual triggers (workflow_dispatch)

### Workflow Execution Order
GitHub Actions runs jobs in parallel by default:
1. All 4 workflows start simultaneously on push
2. Each workflow runs independently
3. No dependencies between workflows
4. Total execution time ≈ slowest workflow

### Expected Behavior
**On successful push:**
- ✅ main.yml completes (install → lint → test)
- ❌ aws.yml completes partially (only install)
- ✅ gcp.yml completes (install → lint → test → format)
- ❌ aws-linux2.yml fails immediately (invalid runner)

### Debugging Failed Workflows
1. Go to GitHub Actions tab
2. Click on failed workflow run
3. Click on failed job
4. Expand failed step
5. Read error message and logs
6. Fix locally and push again

---

## Security Considerations

### Current State
- ⚠️ No Dependabot configured
- ⚠️ No CodeQL security scanning
- ⚠️ No secret scanning
- ✅ Standard .gitignore (excludes .env, venv, etc.)
- ⚠️ No security policy (SECURITY.md)

### Recommended Additions

**Dependabot (.github/dependabot.yml):**
```yaml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

**CodeQL Workflow:**
```yaml
name: "CodeQL"
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: python
      - uses: github/codeql-action/analyze@v3
```

---

## Helpful Commands Reference

### Git Operations
```bash
# Check status
git status

# View recent commits
git log --oneline -10

# Create branch
git checkout -b feature/new-feature

# Push with upstream tracking
git push -u origin branch-name

# View all branches
git branch -a
```

### Python Development
```bash
# Create virtual environment
python3 -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Freeze current dependencies
pip freeze > requirements.txt

# Run Python file
python hello.py
```

### Make Commands
```bash
# Run specific target
make install
make lint
make test
make format

# Run multiple targets
make install lint test

# View Makefile
cat Makefile
```

### GitHub Actions
```bash
# View workflow runs (requires gh CLI)
gh run list

# View specific run
gh run view <run-id>

# Re-run failed jobs
gh run rerun <run-id>

# Watch current run
gh run watch
```

---

## Troubleshooting

### Issue: "make: command not found"
**Solution:** Install make:
- Ubuntu/Debian: `sudo apt-get install build-essential`
- Mac: `xcode-select --install`
- Windows: Install WSL or use Git Bash

### Issue: "python: command not found"
**Solution:** Use `python3` instead, or create alias:
```bash
alias python=python3
```

### Issue: Tests fail with import errors
**Solution:** Ensure virtual environment is activated and dependencies installed:
```bash
source ~/.github-actions-demo/bin/activate
make install
```

### Issue: Workflow fails immediately
**Check:**
1. YAML syntax is valid
2. Runner name is correct
3. Python version is supported
4. Actions versions are not deprecated

### Issue: Pylint fails with R/C errors
**Solution:** These warnings are disabled in Makefile. If enabled, fix issues or add to disable list:
```makefile
pylint --disable=R,C,W0612 hello.py
```

---

## Version History & Migration Notes

### Current State (as of 2025-11-16)
- Python: 3.6-3.7.9 (EOL)
- GitHub Actions: v1-v2 (outdated)
- Workflows: 4 separate files (1 broken, 1 incomplete)

### Recommended Migration Path

**Phase 1: Fix Critical Issues**
1. Fix aws-linux2.yml runner
2. Complete aws.yml workflow
3. Update GitHub Actions to v4/v5

**Phase 2: Modernize Python**
1. Update to Python 3.11/3.12
2. Test all dependencies
3. Update documentation

**Phase 3: Consolidate & Optimize**
1. Merge workflows using matrix strategy
2. Add comprehensive tests
3. Pin dependencies

**Phase 4: Security & Best Practices**
1. Add Dependabot
2. Add CodeQL scanning
3. Add SECURITY.md policy

---

## External Resources

### Official Documentation
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Python GitHub Actions](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python)
- [pytest Documentation](https://docs.pytest.org/)
- [Black Documentation](https://black.readthedocs.io/)
- [Pylint Documentation](https://pylint.pycqa.org/)

### Related Projects
- [Original Demo Video](https://www.youtube.com/watch?v=4gbUYOgALik)
- [Pragmatic AI Labs](https://paiml.com)

### Tools
- [act - Run GitHub Actions Locally](https://github.com/nektos/act)
- [yamllint - YAML Linter](https://github.com/adrienverge/yamllint)
- [GitHub CLI](https://cli.github.com/)

---

## AI Assistant Best Practices

### When Modifying This Repository

1. **Always check UPDATES.md first** - Understand current state
2. **Read workflow files before suggesting changes** - Don't assume structure
3. **Test locally when possible** - Use `make` commands
4. **Respect the educational purpose** - Keep examples simple and clear
5. **Update documentation** - Modify this file when making significant changes
6. **Consider backwards compatibility** - This is a learning resource
7. **Explain your changes** - Educational value is key

### When Asked to Fix Issues

1. **Identify the root cause** - Don't just patch symptoms
2. **Suggest multiple approaches** - Explain trade-offs
3. **Provide working code** - Test syntax before suggesting
4. **Update related files** - Workflows, Makefile, requirements
5. **Consider impact** - How does this affect learners?

### When Adding Features

1. **Keep it simple** - Focus on demonstrating concepts
2. **Document thoroughly** - This is for learning
3. **Add tests** - Show testing best practices
4. **Update workflows** - Ensure CI/CD catches issues
5. **Update UPDATES.md** - Track what's been added

---

## Conclusion

This repository is a **learning tool** focused on GitHub Actions CI/CD workflows. The application code is intentionally minimal to keep focus on the automation and testing infrastructure. When working with this codebase, prioritize:

1. **Clarity** over complexity
2. **Working examples** over advanced features
3. **Educational value** over production-readiness
4. **Best practices** even in simple code

The repository currently has several issues that need addressing (documented in UPDATES.md), but these also serve as learning opportunities for understanding common CI/CD pitfalls and how to resolve them.

---

**Last Updated:** 2025-11-16
**Maintained By:** Claude AI Assistant
**For Questions:** See UPDATES.md or repository README.md
