# FieldBrief AI — final submission review, November 29, 2026

Status: prepared draft, not submitted. The founder has accepted considering submission tonight with an explicitly disclosed access limitation, and requested a final audit before proceeding. This checklist supersedes older preparation notes.

## Completed

- [x] iOS app uses Firebase AI Logic for actual on-device Apple Foundation Models inference and consent-controlled Gemini fallback. No no-config Apple SDK bypass remains.
- [x] App Check is configured; private development attestation used in verified tests. Release App Attest is not claimed as verified.
- [x] Entrant-owned backend: App Check and bounded Gemini request succeeded November 29.
- [x] Own-project iPhone 16 build passed; two tests passed for local generation with cloud off and ordinary context-pressure hybrid fallback, including explicit consent and consent reset.
- [x] A separately registered evaluation credential passed one real ordinary-hybrid test. It was subsequently revoked; this remains historical execution evidence, not currently supplied judge access.
- [x] Established baseline: 29 core tests passed; eight synthetic comparison scenarios evaluated the combined application, not raw model accuracy.
- [x] Public MIT source, dependency attribution, runtime integration, setup instructions and bounded test evidence are present.
- [x] Main English video published; approximately 2:44, within three minutes. Optional technical video approximately 1:17 is linked as supplementary evidence.
- [x] Three screenshots depict the real app with fictional maintenance data and no visible secrets.
- [x] Draft covers the audience, problem, feature workflow, hybrid architecture, human confirmation, work developed during the contest, AI coding assistance and limitations.
- [x] Saved submission fields contain no Firebase configuration, production API keys or App Check secrets. No TestFlight link is claimed.

## Remaining limitations and decisions

- [ ] Ready-to-install judge build or independently verified judge installation. Source builds need Xcode, Apple signing and authorized Firebase configuration; a clean clone does not generate briefs by itself. The entrant funds its own backend; judges should not enable personal billing.
- [ ] Unrestricted evaluation availability throughout judging is not certified. A passing own-project test is not a guarantee of future credit, quota or uptime.
- [ ] Final founder review and actual Devpost submission confirmation.

TestFlight is not explicitly required. The official rules accept development App Check debug tokens, but forbid production API keys and live project secrets in submission materials. Hosted/test-build access is encouraged, and the rules also impose evaluation-availability requirements. Judges can choose video-only review; that discretion is not a waiver of the availability requirement. Do not assume a later TestFlight link or post-deadline repository changes will be evaluated without written permission.

## Timing and sources

Submission deadline: November 30, 2 PM Pacific / December 1, 3:30 AM IST. Judging ends December 16, 2 PM Pacific / December 17, 3:30 AM IST.

[Official rules](https://firebasehybridaihackathon.devpost.com/rules) · [Official FAQ](https://firebasehybridaihackathon.devpost.com/details/faqs)

No new app features or paid inference calls are needed for this audit. Keep the entrant's ₹1,000 experimental project cap and auto-reload off; the cap can have delayed overages. Final submission status changes only after the actual confirmation is observed.
