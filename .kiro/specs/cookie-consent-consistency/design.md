# Cookie Consent Consistency Bugfix Design

## Overview

The site has two distinct bugs in its cookie consent implementation. First, the banner text
diverges across pages: `index.html`, `post.html`, `about.html`, and `contact.html` all claim
the site does not use invasive third-party tracking, while `privacy.html` correctly discloses
third-party advertising cookies — a direct contradiction. Second, `post_full.html` has no
cookie banner at all, meaning visitors to that page receive zero consent disclosure.

The fix is to define a single canonical banner HTML+JS snippet that honestly discloses both
local storage usage and third-party ad network usage, then replace every divergent banner with
that snippet and add the missing banner to `post_full.html`.

## Glossary

- **Bug_Condition (C)**: The condition that identifies a page as defective — either its banner
  text differs from the canonical wording, or it has no banner at all.
- **Property (P)**: The desired state after the fix — every page displays the identical canonical
  banner with honest ad-network disclosure and a Privacy Policy link.
- **Preservation**: The consent-suppression logic (`localStorage` key `cookieConsent`), the
  Accept button behavior, the show-on-load behavior, and the visual styling must remain unchanged.
- **cookie-banner snippet**: The `<div id="cookie-banner">` element plus its accompanying
  `<script>` block that controls show/hide logic.
- **canonical wording**: The single agreed-upon banner text that discloses local storage for
  essential features AND potential ads via third-party advertising networks, with a Privacy
  Policy link.
- **acceptCookies()**: The JS function that sets `localStorage.cookieConsent = 'true'` and
  hides the banner.

## Bug Details

### Bug Condition

The bug manifests in two forms:

1. **Wording inconsistency** — a page has a banner but its text does not match the canonical
   wording (either omits ad-network disclosure or uses different phrasing).
2. **Missing banner** — a page has no `#cookie-banner` element at all.

**Formal Specification:**
```
FUNCTION isBugCondition(page)
  INPUT: page — one of the six HTML files on the site
  OUTPUT: boolean

  hasNoBanner    := page does NOT contain element with id="cookie-banner"
  wrongWording   := page contains id="cookie-banner"
                    AND bannerText(page) != CANONICAL_BANNER_TEXT

  RETURN hasNoBanner OR wrongWording
END FUNCTION
```

### Examples

- `index.html` — has banner, but text says "We do not sell your personal data or use invasive
  third-party tracking" with no mention of ads → **wrong wording** (bug condition holds)
- `about.html` — has banner, text says "We do not sell your personal data or use invasive
  third-party tracking" → **wrong wording** (bug condition holds)
- `contact.html` — same as about.html → **wrong wording** (bug condition holds)
- `post.html` — same as index.html → **wrong wording** (bug condition holds)
- `privacy.html` — has banner, text mentions third-party cookies for personalized ads, but
  wording still differs from the canonical unified text → **wrong wording** (bug condition holds)
- `post_full.html` — no `#cookie-banner` element present → **missing banner** (bug condition holds)

## Expected Behavior

### Preservation Requirements

**Unchanged Behaviors:**
- A visitor who has previously accepted consent (`localStorage.getItem('cookieConsent')` is
  truthy) must continue to see no banner on any page.
- Clicking the Accept button must continue to call `localStorage.setItem('cookieConsent', 'true')`
  and immediately hide the banner (`display: none`).
- A visitor who has not yet accepted must continue to see the banner on page load.
- The banner must continue to render fixed at the bottom of the viewport with the same visual
  styling: white background, top border, box-shadow, centered text, blue Accept button.

**Scope:**
All behavior that does NOT involve the banner text content or the presence of the banner on
`post_full.html` must be completely unaffected. This includes:
- All page content, navigation, and footer links
- The reading-progress bar on applicable pages
- Post rendering and "you might also like" logic
- Admin functionality

## Hypothesized Root Cause

1. **Copy-paste divergence over time**: The banner snippet was duplicated into each HTML file
   independently. As the privacy policy evolved (adding ad-network disclosure), only `privacy.html`
   was updated, leaving all other pages with the old, inaccurate wording.

2. **post_full.html was created from a different template**: The file uses a different site
   identity ("keepITminimal." vs "keepITsimple") and its CSS block contains no `.cookie-banner`
   rule and no banner HTML, suggesting it was scaffolded from a separate template that never
   included the consent snippet.

3. **No shared component or include mechanism**: Because this is a static HTML site with no
   build step or server-side includes, there is no single source of truth for the banner — each
   page owns its own copy, making drift inevitable.

## Correctness Properties

Property 1: Bug Condition - Every Page Displays the Canonical Banner

_For any_ page in {index.html, about.html, contact.html, post.html, post_full.html, privacy.html},
after the fix is applied, loading that page SHALL result in a `#cookie-banner` element being
present in the DOM whose visible text matches the canonical wording: disclosing local storage
for essential features, disclosing potential ads via third-party advertising networks, and
containing a link to `privacy.html`.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

Property 2: Preservation - Consent Logic and Styling Are Unchanged

_For any_ page where the bug condition does NOT hold with respect to consent behavior (i.e.,
the accept/suppress logic), the fixed pages SHALL produce the same runtime behavior as the
original pages: the banner is suppressed when `cookieConsent` is set in localStorage, the
Accept button sets `cookieConsent` and hides the banner, and the visual styling (position,
background, border, shadow, button appearance) is identical.

**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

## Fix Implementation

### Canonical Banner Snippet

The unified snippet to be placed on every page (just before `</body>` or at the end of the
file, consistent with existing page structure):

```html
<div id="cookie-banner" class="cookie-banner">
  <p>We use local storage for essential features like offline capability and saving your
  preferences. This site may also serve ads via third-party advertising networks (e.g.,
  Google AdSense or similar), which may use cookies.<br>Read our
  <a href="privacy.html">Privacy Policy</a> to learn more.</p>
  <button onclick="acceptCookies()">Accept</button>
</div>
<script>
  (function() {
    if (!localStorage.getItem('cookieConsent')) {
      document.getElementById('cookie-banner').style.display = 'block';
    }
    window.acceptCookies = function() {
      localStorage.setItem('cookieConsent', 'true');
      document.getElementById('cookie-banner').style.display = 'none';
    };
  })();
</script>
```

### Changes Required

**Files**: `index.html`, `about.html`, `contact.html`, `post.html`, `privacy.html`, `post_full.html`

1. **Replace divergent banner HTML** (index, about, contact, post, privacy): Locate the existing
   `<div id="cookie-banner" ...>...</div>` block and replace it with the canonical snippet above.

2. **Replace divergent banner JS** (index, about, contact, post, privacy): The existing inline
   `<script>` that controls banner show/hide is already part of the canonical snippet above, so
   replacing the full snippet handles this automatically.

3. **Add missing `.cookie-banner` CSS** (post_full.html): The file has no `.cookie-banner` CSS
   rule. Add the same rule used on other pages to the existing `<style>` block.

4. **Add missing banner snippet** (post_full.html): Append the canonical banner HTML+JS snippet
   at the end of the file.

5. **No changes needed** to consent key name (`cookieConsent`), localStorage API calls, button
   styling, or any other page content.

## Testing Strategy

### Validation Approach

Two-phase approach: first confirm the bug is observable on the unfixed code, then verify the
fix satisfies both correctness properties.

### Exploratory Bug Condition Checking

**Goal**: Surface counterexamples demonstrating the inconsistency BEFORE applying the fix.
Confirm the root cause (copy-paste drift + missing template).

**Test Plan**: For each page, parse the DOM and assert that `#cookie-banner` exists and its
text content matches the canonical wording. Run on unfixed code to observe failures.

**Test Cases**:
1. **index.html banner text check**: Assert banner text contains ad-network disclosure
   (will fail — text says "no invasive third-party tracking")
2. **about.html banner text check**: Same assertion (will fail — same incorrect wording)
3. **contact.html banner text check**: Same assertion (will fail — same incorrect wording)
4. **post.html banner text check**: Same assertion (will fail — same incorrect wording)
5. **privacy.html banner text check**: Assert text matches canonical wording exactly
   (will fail — wording differs even though it does mention ads)
6. **post_full.html banner presence check**: Assert `#cookie-banner` exists
   (will fail — element is absent)

**Expected Counterexamples**:
- Banner text on index/about/contact/post omits any mention of advertising or third-party ad networks
- Banner text on privacy.html mentions ads but uses different phrasing than canonical
- post_full.html has no `#cookie-banner` element in the DOM

### Fix Checking

**Goal**: Verify that for all pages where the bug condition holds, the fixed pages satisfy Property 1.

**Pseudocode:**
```
FOR ALL page WHERE isBugCondition(page) DO
  dom := parsePage(page)
  banner := dom.getElementById('cookie-banner')
  ASSERT banner IS NOT NULL
  ASSERT banner.textContent CONTAINS 'local storage'
  ASSERT banner.textContent CONTAINS 'third-party advertising'
  ASSERT banner.querySelector('a[href="privacy.html"]') IS NOT NULL
END FOR
```

### Preservation Checking

**Goal**: Verify that for all pages, the consent logic behavior is unchanged after the fix.

**Pseudocode:**
```
FOR ALL page IN allPages DO
  -- Suppression behavior
  SET localStorage.cookieConsent = 'true'
  ASSERT banner.style.display = 'none'  -- same as original

  -- Accept behavior
  CLEAR localStorage.cookieConsent
  ASSERT banner.style.display = 'block'  -- same as original
  CALL acceptCookies()
  ASSERT localStorage.getItem('cookieConsent') = 'true'  -- same as original
  ASSERT banner.style.display = 'none'  -- same as original
END FOR
```

**Testing Approach**: Property-based testing is well-suited here because we can generate
arbitrary localStorage states and verify the banner show/hide logic is deterministic and
consistent across all pages.

**Test Cases**:
1. **Consent suppression preservation**: With `cookieConsent` set, banner stays hidden on all
   six pages — observe on unfixed code, then verify unchanged after fix
2. **Accept button preservation**: Clicking Accept sets key and hides banner — observe on
   unfixed code, then verify unchanged after fix
3. **Show-on-load preservation**: Without `cookieConsent`, banner is visible on page load —
   observe on unfixed code, then verify unchanged after fix
4. **Visual styling preservation**: Banner CSS (position fixed, bottom 0, background #fff,
   border-top, box-shadow, button color) is identical before and after fix

### Unit Tests

- For each of the six pages: assert `#cookie-banner` element exists after fix
- For each of the six pages: assert banner text contains canonical disclosure phrases
- For each of the six pages: assert Privacy Policy link (`href="privacy.html"`) is present in banner
- For `post_full.html` specifically: assert `.cookie-banner` CSS rule is present in `<style>`

### Property-Based Tests

- Generate random localStorage states (key present/absent, various values) and verify banner
  visibility follows the rule: hidden iff `cookieConsent` is truthy, across all six pages
- Generate random sequences of accept/clear actions and verify localStorage and banner state
  remain consistent (idempotent accept, correct suppression)

### Integration Tests

- Load each page in a browser context without `cookieConsent` set → banner visible on all six
- Load each page with `cookieConsent = 'true'` → banner hidden on all six
- Click Accept on each page → banner hides, `cookieConsent` written to localStorage
- Navigate between pages after accepting on one → banner remains hidden on all subsequent pages
