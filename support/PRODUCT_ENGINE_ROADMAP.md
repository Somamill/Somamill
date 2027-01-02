# Public product-directory roadmap

Planning snapshot: 2027-01-02. This repository is the public profile and support directory; it does not own application source or unpublished development records. Retain the existing product identity and localized profile. Product behavior belongs to each owning repository. The public Brand Kit's [catalogue](https://github.com/Somamill/dot-brand-kit/blob/main/CATALOGUE.md) is the membership source; the public [app site](https://apps.miller-max.com/) is a separate presentation surface.

| Priority | Directory feature | Acceptance |
|---|---|---|
| P0 | Trustworthy links and status | Audit actual public app/store/support/privacy destinations, HTTP behavior, canonical product name/icon and platform status. Distinguish Store availability, community download, preview/source candidate and unsupported; do not infer release from private build or PR. Avoid misleading mailto links labeled GitHub issue. |
| P0 | Clear support path | One verified support contact per product, accurate issue link only for public issue tracker open to feedback, concise version/OS/reproduction guidance. Ask users not to send passwords, license keys, media files, private URLs or personal records. Link applicable privacy policy and distribution-specific limits. |
| P1 | Localized catalogue | Keep English, German and Japanese profile pages structurally equivalent for product identity and links. Use native proofreading; label missing translations honestly. Avoid copy/pasting long marketing claims across languages. Content language and actual interface locale coverage differ. |
| P1 | Catalogue consistency and accessibility | Prefer source-of-truth public product profile/icon URLs and descriptive alt text, meaningful link labels and mobile-readable short tables. Check broken anchors, image URLs, light/dark readability, keyboard/screen reader and no reliance on decorative badges. |
| P2 | Reviewed snapshot process | Propose small reproducible link/locale/identity checks where useful, keeping generated data public-only. Verify the current source when updating; store evidence date and official public URL, not private repository branches, unpublished versions, payment information or developer account data. |

## Product-specific support boundaries

Yomiba: distinguish local reading/import and optional service connections; do not imply all editions have identical capabilities. Sovo: separate native Store and Android/BOOX experiences, support playback with version/platform and anonymized symptom. Dict: offline lookup and documented optional packs; never request personal queries or private databases. Other public entries: use only verified public support/privacy pages from directory and catalogue, including preview designation where appropriate (e.g. Yume project preview). No private build status, release numbers, monetization activation, account data or unverified future promise in public copy. Do not alter unrelated independent projects.

No live changes, expanded visibility, new data collection or distribution are authorized by this roadmap.

## Agent-executable directory task queue

Evidence is a source inspection, not link availability testing. Work only on public directory/support documents, not app code or private records. Read current public catalogue, public listing and relevant open PR before any claim; an unverified destination stays unresolved.

### DIR-01 — P0 | Accurate contact affordance (existing #8)
- Source: `support/dict/SUPPORT.md` and `support/read/SUPPORT.md` label mailto URLs as GitHub issues on the inspected base; draft #8 already proposes correction. `support/sovo/SUPPORT.md` has a correctly labelled email link.
- Work: reconcile #8 rather than duplicating it; inspect other docs for false issue labels and fix only observed mismatches. Email must be labelled email, GitHub issue only an actually verified public issue tracker.
- Checks: from root `git grep -n -i 'GitHub issue' -- '*.md'`; inspect each hit's actual target, render Markdown and verify relative paths with `git ls-files`. Acceptance: zero misleading issue/mail links; no new external outreach or public private tracker link.

### DIR-02 — P0 | Verified app directory and distribution distinctions (gap)
- Source: `README.md`, `README.de.md`, `README.ja.md`, `support/README.md`; public brand catalogue and public support destinations. Current support directory explicitly labels Yume as preview; Store and Android/BOOX links are separate.
- Work: inventory rows by canonical public product identity, support route, public store/preview/community target and verified language/edition scope. Check each public URL and actual destination title/product ID, not merely HTTP status. Mark unverifiable links pending; don't invent current store release or platform status.
- Checks: `git grep -n -E 'apps\.apple\.com|github\.com/Somamill|apps\.miller-max\.com' -- README*.md support/README.md`; use browser/read-only checks for official public destinations and record date/URL. Accept exactly one verified identity per row, truthful preview/distribution label, no private/unreleased data. Depends on DIR-01 for correct labels.

### DIR-03 — P1 | Equivalent German/Japanese/English public profile (gap)
- Source: same three README variants have different layout and localized App Store locale URLs; product IDs, not country path, establish cross-locale identity.
- Work: compare canonical row sets, Store product IDs, link roles and features within dot product sections; preserve independently authored layout and native phrasing. Carry corrections to affected languages; do not alter unrelated independent projects. Distinguish UI languages from catalogue translation.
- Checks: `git diff --check`, inspect product row/link identity in all three rendered README pages; for new deterministic check use Python standard library local fixture (not a pre-existing command). Accept matching verified core identity/status and native-readable German/Japanese/English; log unverified translation rather than claim full locale coverage. Depends on DIR-02.

### DIR-04 — P1 | Support privacy and edition-aware triage (gap)
- Source: `support/read/SUPPORT.md` documents local EPUB and optional connections; `support/dict/SUPPORT.md` minimalist; `support/sovo/SUPPORT.md` already asks version/OS and excludes private books. Each applicable privacy notice is in support subdirectory.
- Work: standardize concise minimal reproduction guidance (version, OS, action, expected/observed symptom); add edition-specific local vs remote issue entry and verified applicable privacy link. Clarify no secrets, identities, private media/book files or paid account data. Preserve existing policy; if actual collection/processing not verified, do not revise legal privacy claims.
- Checks: inspect each relative support/privacy target against `git ls-files 'support/**'`, review rendered Markdown and anonymous sample report for data minimization, verify public link targets. Accept no unnecessary collection or edition confusion. Depends on DIR-01 and DIR-02.

### DIR-05 — P2 | Accessible durable profile navigation (gap)
- Source: English README uses linked image icons, responsive picture, navigation anchors; localized tables use icon + textual names; images hosted in public profile/Brand Kit.
- Work: verify every in-page anchor, image URL/alt semantics and mobile wrapping; linked icons retain meaningful accessible name, decorative duplicate adjacent icons may have empty alt. Preserve brand identity, no fake badges, no new tracking. Do not replace public icon URLs with private assets.
- Checks: `git diff --check`, verify relative anchors by rendered GitHub public preview on desktop/mobile, keyboard tab navigation and accessible names; actual screenshot only if public content. Accept no broken anchor or inaccessible icon-only link, honest list of unreachable remote resources. Depends on DIR-02/03.

### Execute exactly one item
Read AGENTS + handoff, refresh main and active PRs, choose highest unblocked DIR ID. Reproduce and record public evidence only, edit scoped docs on separate branch, check links/locales and rendered layout where available, update task status/evidence with exact revision/date, push non-force branch and verify PR remote head. No privacy/account changes, app release, contact message or action on other repositories.
