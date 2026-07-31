# GitHub Profile Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an animated, bilingual, recruiter-focused GitHub profile for Ahmed Mohammed Al-Yousofi centered on Frappe and ERPNext software engineering.

**Architecture:** `README.md` owns semantic content and gracefully degrading presentation. A repository-owned SVG provides the branded hero animation without JavaScript, while a dependency-free Python validator enforces UTF-8 integrity, required positioning, safe claims, and resolvable local assets.

**Tech Stack:** GitHub Flavored Markdown, SVG 1.1/CSS animation, Python 3 standard library

## Global Constraints

- Primary identity: **Frappe / ERPNext Software Engineer & Technical Consultant**.
- English is primary; a concise Arabic introduction is included without duplicating the full README.
- Project management appears only as a supporting delivery capability.
- Never publish private source code, operational data, or unverified metrics.
- Do not use arbitrary skill percentages or fabricated testimonials.
- The README must remain useful when external cards fail.
- All repository-owned text files must be valid UTF-8.
- All local README asset references must resolve.

---

## File Map

- `README.md`: profile narrative, calls to action, selected work, capabilities, workflow, statistics, and contact links.
- `assets/profile-hero.svg`: self-contained animated hero with a dark navy/cyan/violet identity and accessible text.
- `scripts/validate_profile.py`: dependency-free structural, encoding, wording, and local-asset validation.
- `tests/test_validate_profile.py`: unit tests for the validator and a repository-level acceptance test.

### Task 1: Profile Validation Contract

**Files:**
- Create: `scripts/validate_profile.py`
- Create: `tests/test_validate_profile.py`

**Interfaces:**
- Consumes: a repository root passed as `pathlib.Path`
- Produces: `validate_profile(root: Path) -> list[str]`, where an empty list means valid
- Produces: CLI exit code `0` for valid and `1` for validation errors

- [ ] **Step 1: Write failing validator tests**

Create tests using `unittest` and `tempfile`. Cover valid UTF-8, mojibake detection, missing required title, forbidden percentage badges, missing local image references, and a repository-level validation call:

```python
class ValidateProfileTests(unittest.TestCase):
    def test_reports_mojibake_and_missing_asset(self):
        root = self.make_repo(
            "# Frappe / ERPNext Software Engineer & Technical Consultant\n"
            "Bad text: ñ???\n<img src=\"assets/missing.svg\">\n"
        )
        errors = validate_profile(root)
        self.assertTrue(any("mojibake" in error for error in errors))
        self.assertTrue(any("missing local asset" in error for error in errors))

    def test_current_repository_meets_profile_contract(self):
        errors = validate_profile(Path(__file__).resolve().parents[1])
        self.assertEqual([], errors)
```

- [ ] **Step 2: Run tests and confirm the new module is missing**

Run: `python -m unittest tests.test_validate_profile -v`

Expected: FAIL because `scripts.validate_profile` does not exist.

- [ ] **Step 3: Implement the validator**

Implement `validate_profile(root)` with only the standard library:

```python
REQUIRED_TEXT = (
    "Frappe / ERPNext Software Engineer & Technical Consultant",
    "مهندس برمجيات",
)
FORBIDDEN_TEXT = ("ñ???", "ƒ??", "Client A", "Client B")
LOCAL_IMAGE = re.compile(r'<img[^>]+src=["\'](?!https?://)([^"\']+)', re.I)

def validate_profile(root: Path) -> list[str]:
    errors: list[str] = []
    readme = root / "README.md"
    try:
        text = readme.read_text(encoding="utf-8")
    except UnicodeDecodeError as exc:
        return [f"README.md is not valid UTF-8: {exc}"]
    for required in REQUIRED_TEXT:
        if required not in text:
            errors.append(f"missing required text: {required}")
    for forbidden in FORBIDDEN_TEXT:
        if forbidden in text:
            errors.append(f"mojibake or placeholder detected: {forbidden}")
    if re.search(r"(?:ERPNext|Frappe|Python)-\d{2,3}%", text):
        errors.append("arbitrary skill percentage detected")
    for relative in LOCAL_IMAGE.findall(text):
        target = root / unquote(relative.split("?", 1)[0])
        if not target.is_file():
            errors.append(f"missing local asset: {relative}")
    return errors
```

Add a `main()` that prints each error and exits with status `1`, or prints `Profile validation passed.` and exits with `0`.

- [ ] **Step 4: Run focused validator tests**

Run: `python -m unittest tests.test_validate_profile.ValidateProfileTests.test_reports_mojibake_and_missing_asset -v`

Expected: PASS.

- [ ] **Step 5: Commit the validation contract**

```bash
git add scripts/validate_profile.py tests/test_validate_profile.py
git commit -m "test: add GitHub profile validation contract"
```

### Task 2: Animated Brand Hero

**Files:**
- Create: `assets/profile-hero.svg`
- Modify: `tests/test_validate_profile.py`

**Interfaces:**
- Consumes: GitHub's Markdown image rendering
- Produces: `assets/profile-hero.svg`, a 1200×360 self-contained SVG with title and description metadata

- [ ] **Step 1: Add a failing SVG acceptance test**

```python
def test_hero_is_accessible_and_self_contained(self):
    root = Path(__file__).resolve().parents[1]
    hero = (root / "assets/profile-hero.svg").read_text(encoding="utf-8")
    self.assertIn("<title>", hero)
    self.assertIn("<desc>", hero)
    self.assertIn("@keyframes", hero)
    self.assertNotIn("http://", hero)
    self.assertNotIn("https://", hero)
```

- [ ] **Step 2: Run the SVG test and confirm the asset is absent**

Run: `python -m unittest tests.test_validate_profile.ValidateProfileTests.test_hero_is_accessible_and_self_contained -v`

Expected: FAIL with `FileNotFoundError`.

- [ ] **Step 3: Create the animated SVG**

Create a `viewBox="0 0 1200 360"` SVG containing:

- `<title>Ahmed Al-Yousofi — Frappe and ERPNext Software Engineer</title>`
- `<desc>Animated dark technical banner with cyan and violet accents.</desc>`
- Deep navy gradient background
- Subtle grid and orbit paths
- Cyan/violet animated light accents using CSS `@keyframes`
- Static readable name and role text
- Compact capability line: `ERP Architecture • Custom Apps • Integrations • Automation`
- `@media (prefers-reduced-motion: reduce)` that disables animation

Use system fonts and no external image, script, font, or URL dependency.

- [ ] **Step 4: Run the SVG acceptance test**

Run: `python -m unittest tests.test_validate_profile.ValidateProfileTests.test_hero_is_accessible_and_self_contained -v`

Expected: PASS.

- [ ] **Step 5: Commit the hero asset**

```bash
git add assets/profile-hero.svg tests/test_validate_profile.py
git commit -m "feat: add animated profile hero"
```

### Task 3: Recruiter-Focused Bilingual README

**Files:**
- Modify: `README.md`
- Modify: `tests/test_validate_profile.py`

**Interfaces:**
- Consumes: `assets/profile-hero.svg`, verified experience from the existing portfolio resume, and stable public profile links
- Produces: a GitHub-compatible, mobile-readable profile README

- [ ] **Step 1: Add failing content hierarchy assertions**

```python
def test_readme_has_required_sections_in_order(self):
    text = (Path(__file__).resolve().parents[1] / "README.md").read_text(encoding="utf-8")
    headings = [
        "About Me", "Selected ERP Work", "Core Capabilities",
        "Technology Stack", "How I Deliver", "GitHub Activity", "Let's Connect"
    ]
    positions = [text.index(heading) for heading in headings]
    self.assertEqual(positions, sorted(positions))
    self.assertIn("ZATCA", text)
    self.assertIn("Client confidential", text)
```

- [ ] **Step 2: Run the content test and confirm the old README fails**

Run: `python -m unittest tests.test_validate_profile.ValidateProfileTests.test_readme_has_required_sections_in_order -v`

Expected: FAIL because the old README does not have the required hierarchy.

- [ ] **Step 3: Replace the README with the approved narrative**

Build the README in this exact order:

1. Local animated hero image with descriptive alt text
2. Centered primary title and two-line English value proposition
3. Short Arabic introduction in an RTL paragraph
4. Focused badges: Portfolio, LinkedIn, Email, ERPNext Community
5. `About Me` with four evidence-based bullets
6. `Selected ERP Work` with these verified entries:
   - Saudi trading company ERPNext implementation: Finance, Buying, Sales, ZATCA e-invoicing, migration, deployment, and training
   - Yemen public works contribution: contracts, bidding, and finance modules; mark client details confidential
   - Multi-domain Frappe customization: HR, education, finance, workflow automation, integrations, and support; mark client details confidential
7. `Core Capabilities` as a concise two-column HTML table
8. `Technology Stack` badges without proficiency percentages
9. `How I Deliver`: Discover → Architect → Build → Integrate → Deploy → Improve
10. `GitHub Activity` with consistently themed Stats, Streak, Top Languages, and Activity Graph cards
11. `Currently Focused On` with Frappe applications, ERP integrations, automation, and reliable deployment
12. `Let's Connect` with a direct employment/consulting call to action

Do not include the unverified dashboard path or the absent `dynamic_card.svg`. Use absolute public URLs only for external services and repository-relative paths only for owned assets.

- [ ] **Step 4: Run all profile tests and the CLI validator**

Run: `python -m unittest tests.test_validate_profile -v`

Expected: all tests PASS.

Run: `python scripts/validate_profile.py`

Expected: `Profile validation passed.` and exit code `0`.

- [ ] **Step 5: Inspect the Markdown diff and encoding**

Run: `git diff --check`

Expected: no whitespace errors.

Run: `rg -n "ñ|ƒ|™|�|Client A|Client B|-[0-9]{2,3}%" README.md assets/profile-hero.svg`

Expected: no matches.

- [ ] **Step 6: Commit the completed profile**

```bash
git add README.md assets/profile-hero.svg scripts/validate_profile.py tests/test_validate_profile.py
git commit -m "feat: redesign GitHub profile"
```

### Task 4: Final Rendering and Link Verification

**Files:**
- Modify if required by verification: `README.md`
- Modify if required by verification: `assets/profile-hero.svg`

**Interfaces:**
- Consumes: completed README and SVG
- Produces: final verification evidence with no known broken owned assets or malformed public URLs

- [ ] **Step 1: Validate all repository-owned references**

Run: `python scripts/validate_profile.py`

Expected: `Profile validation passed.`

- [ ] **Step 2: Verify public HTTPS URLs**

Extract public README links and request them with redirects enabled. Record providers that intentionally reject automated requests separately from genuine `404` responses. Owned GitHub, LinkedIn, community, and portfolio URLs must not return `404`.

- [ ] **Step 3: Render-preview the README**

Open the repository README in a GitHub-compatible preview or local browser preview. Verify desktop and narrow mobile widths, Arabic direction, hero legibility, card alignment, and graceful behavior when a remote card is unavailable.

- [ ] **Step 4: Run the complete final verification**

Run: `python -m unittest tests.test_validate_profile -v`

Expected: all tests PASS.

Run: `git diff --check`

Expected: no whitespace errors.

- [ ] **Step 5: Commit verification-only corrections if any**

```bash
git add README.md assets/profile-hero.svg
git commit -m "fix: polish GitHub profile rendering"
```

Skip this commit when verification requires no corrections.
