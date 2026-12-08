# DoorQuests

**Choose Your Path. Find the Truth. Unlock the Impossible.**

**Created by The Axiom Continuum.**

[Explore DoorQuests](https://doorquests.com/) · [Universortals](https://doorquests.com/universortals/) · [Contact](https://doorquests.com/contact.html)

## About this repository

`doorquests/doorquests-web` contains the public website and browser-based interactive experiences for **DoorQuests**, an independently operated creative entertainment and learning project. Its experiences can involve storytelling, investigation, problem-solving, simulated decisions, practical exploration, and original fictional worlds.

The website began with four classic collections:

- **Doortals** — interactive stories and branching adventures.
- **Cluortals** — mysteries, cases, and deductive investigations.
- **Chaortals** — interactive challenges and puzzles.
- **Gamortals** — playable games and game-like experiences.

DoorQuests now extends beyond those original doors:

- **Universortals** — the gateway to four categories: Imaginortals (playable, current intended scope complete), Developortals (playable, partially complete), Somedortals (concept only), and Knockortals (visitor ideas).
- **Developortals** includes developing collections such as Chessortals, Literortals and Etymortals, which offer playable Early Access experiences.
- **Possibortals** — an expanded family of experimental interactive experiences, with Original Possibortals and the named **Boundless**, **Resonance**, **Genesis**, and **Enigma** wings.

**Availability varies by destination.** A collection page may include playable experiences, work in development, and conceptual previews. A listed experience is not necessarily published, independently playtested, or finally accepted.

## Repository structure

- `index.html` — main DoorQuests landing page.
- `stories/`, `cases/`, `challenges/`, `games/` — classic experience directories, respectively Doortals, Cluortals, Chaortals and Gamortals.
- `universortals/`, `imaginortals/`, `developortals/`, `somedortals/`, `knockortals/` — expanded collection gateways.
- `starthere/`, `discover/`, `discortals/` — orientation, discovery and exploration routes.
- `docs/` — maintenance guidance and historical documents.
- `possibortals/` — Possibortals directory; individual experiences may live in their own top-level collection folders.
- `gradortals/`, `kidortals/`, and other collection folders — collection pages and individual experiences.
- `assets/` — website imagery and supporting assets where present.
- `contact.html`, `terms.html`, `privacy.html` — public contact and policy pages.
- `COPYRIGHT.md` — repository rights, trademark, and content-use statement.

This is an orientation guide, not an exhaustive list of routes or a declaration that every feature is complete.

## Development and availability

The public website includes independent browser experiences with differing designs and capabilities. Some save optional settings or progress locally in the browser; others do not retain progress or have different persistence controls. Source publication, deployment, independent technical review, actual gameplay playtesting, and Founder approval are **distinct milestones**. Do not infer gameplay certification or final acceptance merely from a live link.

## Local development and maintenance

From an authorized local checkout, run a static HTTP server from the repository root (for example, `python -m http.server 8000 --bind 127.0.0.1`) and visit `http://127.0.0.1:8000/`. Root-relative links expect the repository root to be served. Prefer HTTP over opening individual files directly; local browser storage is origin-specific. Do not use a visitor's existing browser profile for destructive tests.

- [Site map and status conventions](docs/site-map-and-status.md)
- [Maintenance and release workflow](docs/maintenance-and-release.md)
- [Accessibility and QA overview](docs/accessibility-and-qa.md)
- [Linked door opening standard](docs/door-link-policy.md)

Maintenance is coordinated by the project owner; report issues through the contact route below rather than assuming permission to publish or reuse content.

## Copyright, licenses, and trademarks

**Public access to this repository does not, by itself, grant an open-source license or permission to commercially reuse its contents.** Consult [COPYRIGHT.md](COPYRIGHT.md) and the [Website Terms of Use](https://doorquests.com/terms.html). GitHub platform permissions, applicable legal exceptions, pre-existing licenses and third-party rights remain in effect. Third-party libraries, fonts, icons, and assets may carry their own licenses. AI-assisted creation does not automatically establish copyright in solely AI-generated material.

**DOORQUESTS** is the subject of a U.S. federal service-mark application filed October 19, 2026, in International Class 41. An application is not a federal registration; see [COPYRIGHT.md](COPYRIGHT.md) for the specific notice.

## Contact and visitor information

For experience feedback, bugs, accessibility concerns, permissions, and rights or privacy inquiries, contact **[knock@doorquests.com](mailto:knock@doorquests.com)**. Avoid including passwords or sensitive personal information, including identifying information about children.

[Contact](https://doorquests.com/contact.html) · [Privacy Policy](https://doorquests.com/privacy.html) · [Terms of Use](https://doorquests.com/terms.html)

---

**Documentation updated:** December 6, 2026. Earlier deployment-specific notes remain in Git history; this README describes the project rather than serving as a deployment trigger.
