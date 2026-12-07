# DoorQuests — Maintenance and release workflow

**Updated:** December 7, 2026  
**Created by The Axiom Continuum.**

## Controlled maintenance

1. Establish repository, branch, current commit, scope and affected paths. Inspect existing files and relevant dependencies before proposing changes.
2. Separate confirmed defects from improvements and historical records. Obtain Founder approval for a defined change set.
3. Preserve experience URLs, save keys, existing visitor progress, approved visual identity, and frozen candidates. Do not introduce unnecessary dependencies or external services.
4. Prepare and validate complete changes. Prefer one coherent atomic commit; do not force-push or rewrite history. If an atomic submission is unavailable, obtain approval for an alternative.
5. Verify commit, changed-file list, source content, Pages deployment and live behavior separately. Record tests, limitations, and rollback guidance. A successful build is not gameplay qualification.
6. Keep confidential evidence, solutions, internal release records and private repository references outside the public web repository. Preserve historical records.

## Public documentation — Level One spoiler protection

Effective December 7, 2026, public experience READMEs are visitor-facing companions. Include the title, collection, spoiler-free premise, verified play link, general instructions and creator attribution. Do not reveal solutions, answer keys, hidden clues, optimal decision sequences, ending conditions or internal production evidence. Apply the same principle to public catalogues, changelogs and other visitor-facing documents.

Keep detailed design documents, walkthroughs and solution records in authorized private storage. Before replacing any existing public production document, preserve its exact original privately, record the source revision and path, and verify the archived content against the original. Review the replacement for accidental disclosures and verify the intended links and changed paths.

Level One reduces casual discovery of spoilers; it is not access control. Public Git history and client-delivered HTML/JavaScript may still reveal solutions to anyone who deliberately inspects them. Do not rewrite Git history, obfuscate playable source, change gameplay or introduce server-side validation solely for this policy. Stronger protection requires a separate approved design and risk review.

## Release decisions

Source availability, deployment, independent technical review, human playtest and Founder release approval are distinct milestones. Apply the approved DoorQuests Accessibility & Playability Standard (DQ-APS) and mandatory Appendix A; see [accessibility and QA](accessibility-and-qa.md).

An unlisted evaluation build is not access-controlled simply because links are omitted or indexing is discouraged. Keep evaluation candidates out of public cards, sitemaps and discovery recommendations until separately approved. Preserve their review labels and security controls. Never infer approval from a successful deployment.

Early Access is a visitor-facing availability label, not a substitute for the internal release gate. Record the actual authorized disposition, limitations and review obligations; do not equate Early Access or Founder playtest authorization with ordinary GO. Critical hazards and fundamental barriers must not be excused by labeling.

Rollback through a reviewed revert of the affected commit, after checking intervening changes; verify restored behavior and avoid deleting unrelated visitor progress.

Maintenance owner: project maintainer. Release authority: Founder, subject to the governing safety and evidence rules.
