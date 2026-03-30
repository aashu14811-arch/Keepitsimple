# Implementation Plan

- [ ] 1. Write bug condition exploration test
  - **Property 1: Bug Condition** - Divergent or Missing Cookie Banner
  - **CRITICAL**: This test MUST FAIL on unfixed code - failure confirms the bug exists
  - **DO NOT attempt to fix the test or the code when it fails**
  - **NOTE**: This test encodes the expected behavior - it will validate the fix when it passes after implementation
  - **GOAL**: Surface counterexamples that demonstrate the inconsistency exists across pages
  - **Scoped PBT Approach**: Scope the property to each of the six concrete pages; for each page assert `#cookie-banner` exists and its text contains both "local storage" and "third-party advertising"
  - For each page in {index.html, about.html, contact.html, post.html, privacy.html, post_full.html}: parse the HTML, locate `#cookie-banner`, assert text contains "local storage" AND "third-party advertising" AND a link to "privacy.html"
  - Run test on UNFIXED code
  - **EXPECTED OUTCOME**: Test FAILS for all six pages (confirms the bug exists on every page)
  - Document counterexamples found, e.g.:
    - index.html: banner text says "We do not sell your personal data or use invasive third-party tracking" — no ad-network disclosure
    - about.html / contact.html: same incorrect wording as index.html
    - post.html: same incorrect wording as index.html
    - privacy.html: mentions ads but wording differs from canonical text
    - post_full.html: no `#cookie-banner` element present at all
  - Mark task complete when test is written, run, and all failures are documented
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 2. Write preservation property tests (BEFORE implementing fix)
  - **Property 2: Preservation** - Consent Logic and Styling Are Unchanged
  - **IMPORTANT**: Follow observation-first methodology — run the UNFIXED code with non-buggy inputs first
  - Non-buggy inputs here are any localStorage state (cookieConsent set or absent) on any page; the bug condition is about banner text/presence, NOT about consent logic behavior
  - Observe on UNFIXED code:
    - With `localStorage.cookieConsent = 'true'`: banner `display` is `none` on all pages that have a banner (index, about, contact, post, privacy)
    - Without `cookieConsent`: banner `display` is `block` on those same pages
    - Calling `acceptCookies()`: sets `localStorage.cookieConsent = 'true'` and sets banner `display` to `none`
  - Write property-based tests: for all localStorage states (key present with truthy value / key absent), banner visibility follows the rule: hidden iff `cookieConsent` is truthy — across all six pages after fix
  - Write property-based tests: for random sequences of accept/clear actions, localStorage and banner state remain consistent (idempotent accept, correct suppression)
  - Verify tests PASS on UNFIXED code (for pages that have a banner)
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 3. Fix cookie consent consistency across all pages

  - [ ] 3.1 Replace divergent banner snippet on index.html, about.html, contact.html, post.html, and privacy.html
    - For each file: locate the existing `<div id="cookie-banner" ...>...</div>` block and its accompanying inline `<script>` that controls show/hide
    - Replace both with the canonical snippet (div + script) exactly as specified in the design
    - The canonical snippet uses an IIFE and `window.acceptCookies`; remove any `DOMContentLoaded` wrapper used on index.html and post.html
    - Verify the canonical text is present: "local storage for essential features", "third-party advertising networks (e.g., Google AdSense or similar)", link to `privacy.html`
    - _Bug_Condition: isBugCondition(page) — page has `#cookie-banner` but bannerText(page) != CANONICAL_BANNER_TEXT_
    - _Expected_Behavior: every page contains `#cookie-banner` whose text matches canonical wording with ad-network disclosure and Privacy Policy link_
    - _Preservation: consent suppression, Accept button behavior, show-on-load, and visual styling must remain unchanged_
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.3, 3.4_

  - [ ] 3.2 Add missing `.cookie-banner` CSS rule and canonical banner snippet to post_full.html
    - Add the `.cookie-banner` CSS rule block (position fixed, bottom 0, white background, border-top, box-shadow, centered text, blue button) to the existing `<style>` block in post_full.html
    - Append the canonical banner HTML+JS snippet at the end of post_full.html
    - _Bug_Condition: isBugCondition(post_full.html) — page has no `#cookie-banner` element_
    - _Expected_Behavior: post_full.html contains `#cookie-banner` with canonical wording and `.cookie-banner` CSS rule present_
    - _Preservation: all existing post rendering, "you might also like" logic, reading-progress bar, and footer must remain unchanged_
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.3, 3.4_

  - [ ] 3.3 Verify bug condition exploration test now passes
    - **Property 1: Expected Behavior** - Canonical Banner Present on All Pages
    - **IMPORTANT**: Re-run the SAME test from task 1 — do NOT write a new test
    - The test from task 1 asserts `#cookie-banner` exists and text contains "local storage", "third-party advertising", and link to "privacy.html" on all six pages
    - Run bug condition exploration test from step 1 against the fixed files
    - **EXPECTED OUTCOME**: Test PASSES for all six pages (confirms bug is fixed)
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ] 3.4 Verify preservation tests still pass
    - **Property 2: Preservation** - Consent Logic and Styling Are Unchanged
    - **IMPORTANT**: Re-run the SAME tests from task 2 — do NOT write new tests
    - Run preservation property tests from step 2 against the fixed files
    - **EXPECTED OUTCOME**: Tests PASS (confirms no regressions in consent logic or styling)
    - Confirm banner suppression, Accept behavior, show-on-load, and visual styling are identical before and after fix

- [ ] 4. Checkpoint - Ensure all tests pass
  - Run both the bug condition exploration test (task 1) and the preservation property tests (task 2) against the fixed files
  - All six pages must pass the canonical banner check
  - All preservation properties must hold across all six pages
  - Ensure all tests pass; ask the user if any questions arise
