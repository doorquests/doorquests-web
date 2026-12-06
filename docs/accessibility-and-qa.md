# DoorQuests — Accessibility and QA overview

**Updated:** December 6, 2026  
**Created by The Axiom Continuum.**

DoorQuests uses its Founder-approved Accessibility & Playability Standard (DQ-APS v1.0, effective November 24, 2026) and mandatory Appendix A, covering all 55 active WCAG 2.2 Level A/AA criteria. This overview does not replace the governing documents or establish conformance. Authorized maintainers obtain the current approved standard and appendix from the project owner. The external normative reference is [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

New assignments follow the standard; in-progress work transitions at the next controlled revision or publication review. Legacy remediation is incremental, with urgent hazards addressed immediately.

## Evidence and verification

Declare a risk-based verification tier and confirm it in independent review. T1 covers simple/static or choice-based experiences with applicable source, runtime, manual and actual assistive-technology evidence. T2 adds representative complete paths, dynamic control/focus/state testing, an appropriate actual screen-reader/browser pairing and a physical mobile device for applicable touch paths. T3 adds deeper risk-specific testing, including a relevant second AT pairing, applicable real-device environments, timing, interruption, motion and performance. The governing standard determines exact requirements and applicability.

Record the revision/commit, environment, test type, tester, criterion, status, evidence, limitations and disposition. Distinguish source review, automation, browser emulation, actual human interaction, actual assistive technology and physical devices. Missing required evidence is NOT TESTED, not PASS or N/A; N/A requires a reason. Internal waivers are not normative WCAG exceptions.

Evaluate essential controls, keyboard and focus, exit routes, contrast, reflow, touch targets, reduced motion, timing, announcements, alternatives, and safe persistence as applicable. Automated scores alone cannot establish conformance.

## Publication

The governing dispositions are GO, GO WITH CONDITIONS, PREVIEW and HOLD. Ordinary GO requires essential applicable requirements and required evidence; conditional GO cannot excuse essential evidence gaps or fundamental barriers. Preview requires a safe evaluation path and appropriate disclosure; hold when risk or essential barriers preclude safe evaluation. Conditional decisions require recorded ownership, due dates and review triggers (default maximum 90 days to first review). Critical hazards are non-waivable.

No internal release decision, Founder approval or automated score alone establishes formal WCAG conformance or legal compliance. See [maintenance and release](maintenance-and-release.md). Visitors may [report accessibility difficulties](https://doorquests.com/contact.html) without including sensitive personal information.

Maintenance owner: project maintainer and independent QA reviewer; governing policy changes require Founder approval.
