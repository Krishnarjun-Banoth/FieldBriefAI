# FieldBrief AI — submission summary and current access disclosure

Status as of November 30: Devpost submission confirmed at https://devpost.com/software/chimja-fieldbriefai . The founder approved submission with the judge-access limitation explicitly disclosed.

## Project and audience

CHIMJA FieldBriefAI helps maintenance teams returning to customer sites turn rough iPhone notes into reviewed briefs and evidence-linked follow-ups. Site history connects what was observed, what was promised and what remains open.

## Product workflow

Generate and edit structured briefs; remove unsupported suggested actions; save visits under a site; compare current notes with the latest summary and up to eight open follow-ups; review evidence before explicitly confirming completion against a later visit. Preserve prior reports and completion/reopen history, share PDFs, and export or restore history through Files. Restore replaces history after preview.

## Hybrid implementation

All real inference in the current build uses Firebase AI Logic. Apple Foundation Models provides the on-device path. Cloud permission is off by default; after explicit consent the ordinary hybrid session prefers the Apple system model and falls back to Gemini when primary inference fails. App Check protects cloud calls. Optional prior-visit comparison is disclosed in cloud consent. Missing Firebase configuration blocks generation. Firebase initialization/attestation can communicate with services even when cloud inference is off.

## Verified evidence

The established core baseline has 29 passing tests. Eight fictional comparison scenarios evaluate the combined workflow, not unaided model accuracy. Previous iPhone evidence covers reviewed briefs, persistence, confirmation/reopen history, PDF sharing and Files backup/restore. Real local inference and live ordinary Gemini fallback were recorded on the organizer project. On November 29, the entrant-funded own project passed App Check-protected Gemini connectivity, an iPhone build, and two actual iPhone 16 tests for local generation with cloud off and ordinary context-pressure hybrid fallback after consent, including consent reset. A further dedicated evaluation-credential hybrid check passed before that credential was revoked during the access review. No mocked model response or primary failure was used for the ordinary hybrid evidence.

## Media and source

Main English demonstration: https://youtu.be/dhCNSl4RlGE (approximately 2:44).

Optional genuine hybrid proof: https://www.youtube.com/watch?v=4HdksojeCDQ (approximately 1:17).

Public MIT repository: https://github.com/Krishnarjun-Banoth/FieldBriefAI . Both videos show earlier actual execution with the organizer-funded temporary project. The own-project runtime was verified subsequently. Fictional data, human-reviewed output, synthesized narration, edited waits/navigation and privacy redactions are disclosed. Supplementary video review is not guaranteed.

## Work developed during the contest

The SwiftUI app, Firebase integration, structured briefs, consent, sites and visits, evidence-based follow-up review, completion/reopen history, PDF export, backup recovery and automated checks were developed during the contest with AI coding assistance. Standard Apple frameworks and Firebase dependencies are attributed and licensed in the repository.

## Current judge-access limitation

The entrant now funds its own Firebase project, independent of the organizer project expiring after November 30, and intends to maintain it through the end of judging. Future availability remains subject to credits, quotas, caps and operations. There is no TestFlight/App Store build or independently observed judge installation. Source review/build instructions are available, but runtime requires a compatible iPhone, Apple signing and authorized Firebase configuration/App Check. Judges should not fund a separate paid backend. No Firebase configuration, production API key, live project secret or attestation token is included in the saved form.

TestFlight is not explicitly mandatory and development debug tokens are accepted by the official rules. This does not establish that the current source-only configuration-dependent arrangement meets unrestricted evaluation availability. Video-only judging discretion does not waive that requirement. The founder accepted submission with this clearly disclosed risk; no promise is made that a later distribution link or repository change will be accepted after the deadline.

## Other limits

No field-user impact study, broad model-quality benchmark, team sync, automatic cloud history backup, TestFlight distribution, Release App Attest validation or different-physical-device migration is claimed. Model output needs human review; uncertain completion candidates remain open. This is an evaluation prototype, not a production reliability claim.
