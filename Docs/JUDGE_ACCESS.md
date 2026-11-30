# Judge setup and access — entrant-owned backend verified

Supported target: iPhone with iOS 26+ and Apple Intelligence supported, enabled, and downloaded; English interface. Development evidence used iPhone 16 / iOS 26.5 and Xcode 27.1 RC. Simulator UI runs do not prove real on-device inference.

## Source setup

1. Clone the public source repository. Founder approved publication on November 27. Install Xcode and XcodeGen. Use the setup script in the next step to generate the project with pinned dependencies, then select your development team for the app and test targets.
2. For the Firebase AI Logic runtime path, add your Firebase iOS configuration privately at `FieldBriefAI/Configuration/GoogleService-Info.plist` (create the folder if needed), for bundle ID `com.chimja.fieldbriefai`. Run `bash scripts/open_in_xcode.sh` after adding it; this regenerates the project and copies `Dependencies/Package.resolved` into the workspace.
3. Configure Firebase AI Logic and App Check using an authorized project. Debug builds use debug attestation; register the generated token privately in Firebase Console. Do not publish tokens or include production credentials or live Cloud secrets in submission materials. The rules expressly accept development App Check tokens; this entry currently supplies none. Release App Attest is not verified by the Debug test evidence.
4. The entrant now funds an independent Firebase project, `chimja-fieldbriefai`. On November 29, both real local generation with cloud off and ordinary Gemini fallback after explicit consent passed on iPhone 16 using this project. Judges should not enable personal billing to evaluate this entry. Firebase configuration and App Check registration are required for a judge build; arrange authorized private provisioning with the entrant. No credentials are embedded in public source. Without Firebase configuration, generation is blocked; saved-history features remain accessible.
5. Run core tests with `swift test --build-system native`. Run UI checks selectively; cloud tests make real calls when enabled.

## Judge distribution — current access gate

The official rules explicitly accept development App Check debug tokens, while separately prohibiting production API keys and live Google Cloud project secrets in submission materials. Those are distinct provisions: TestFlight is not mandatory, and debug attestation is not automatically disallowed. We conservatively removed the complete live-backend configuration and dedicated evaluation token from the saved entry and revoked that token; the maintainer credential and working application remain unaffected. No live credentials or Firebase configuration are currently supplied in Devpost.

A source build alone is not a ready-to-install judge build: it requires Apple signing, Firebase configuration and valid App Check attestation. Judges should not create or fund their own backend. A configured installable test build is the preferred next step to reduce setup friction; source-based evaluation remains documented with its configuration limitation. TestFlight is not explicitly mandated by the hackathon rules, but it avoids asking judges to build/sign source or handle backend secrets. External TestFlight distribution requires Apple beta review and a working Release App Attest configuration; neither is verified for this app yet. No TestFlight upload has been made.

The source, genuine demonstrations and entrant-funded runtime remain available. This does not by itself prove unrestricted judge access. The founder approved submission with the source-configuration limitation disclosed, and Devpost confirmed receipt. This is not a claim that an installable judge build is available. Judges may choose video-only review, but that does not waive the separate availability requirement.

Sources: [official rules](https://firebasehybridaihackathon.devpost.com/rules), [Apple external TestFlight review](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/).

## Review task

Use fictional sites and notes. Save a first visit containing an open filter task; return to that site, enable comparison, and enter a clear filter-completion note. Review the brief and evidence, save the second visit, then explicitly confirm the candidate. Reopen the site and inspect history and the saved report. Try an uncertain note and confirm no follow-up is automatically closed. Export a private backup before any restore, because restore replaces history.

## Organizer clarification received November 27

Devpost Credits confirmed that Sprint 3 accounts/projects are deleted after Monday, November 30; they cannot be extended and there is no separate evaluation arrangement. The organizer says judging access should use the entrant's own project and that judges are not required to run it. The recorded demonstration therefore preserves the actual live hybrid evidence, while the repository supplies the independently buildable local application and Firebase setup instructions.

[Main product demonstration](https://youtu.be/dhCNSl4RlGE) and [optional 1:17 hybrid execution walkthrough](https://www.youtube.com/watch?v=4HdksojeCDQ).

## Current judging arrangement — November 29 update

The entrant-owned project is active with paid Gemini access, ₹500 prepaid credit at setup, auto-reload off, and a ₹1,000 experimental monthly project cap. Two iPhone tests passed on this project: actual on-device inference with cloud off and ordinary hybrid fallback after explicit consent, followed by consent reset after relaunch. The fallback input was synthetic context-pressure data; it is not a broad reliability benchmark. App Check remained enabled using a private registered development token.

The organizer's temporary project is no longer required for the verified own-project flow. Both published videos accurately show earlier genuine execution on the organizer project; they are not recordings of the new backend. The entrant intends to maintain their own backend through December 16 at 2 PM Pacific (December 17 at 3:30 AM IST). Future availability is subject to credit, quotas, operational monitoring and the monthly cap; it is not guaranteed by one passing test. The cap resets monthly and can have delayed overages.

No TestFlight/App Store distribution is supplied. Independent judge installation is not yet observed. No live project secrets are included in the saved testing field. This source revision includes the Firebase-only inference compliance correction. A dedicated evaluation credential passed a real iPhone ordinary-hybrid test before being revoked during the rules review. The entry is submitted with founder approval of the disclosed access limitation. Source-only access has a known configuration/setup limitation; disclosure does not certify unrestricted availability.

Never publish the temporary login, own-project debug token, payment information, or private configuration. The source has a documented configuration requirement; a judge's self-provisioned paid account is not a substitute for entrant-provided access.

## Maintainer live-test safeguard

Live cloud UI tests skip by default. To run them deliberately on an approved test project, supply `FIELDBRIEF_RUN_LIVE_CLOUD=1` and the private `FIELDBRIEF_APP_CHECK_DEBUG_TOKEN` in the XCTest runner's environment. The test forwards the token as `FIRAAppCheckDebugToken` only to the app process. Keep the token and any generated xctestrun file private; do not commit them. `testOptInGeminiGeneration` exercises direct cloud after consent; `testHybridFallbackWhenLocalUnavailable` uses the ordinary hybrid path and skips if the local model is available. Neither a skip nor a backend-only HTTP success proves the full fallback journey.

The additional `testHybridFallbackAfterRealLocalContextFailure` supplies high-token fictional inventory notes within the character limit. It uses an available real primary model and the normal hybrid session; its Gemini route passed on iPhone November 27. It does not change device settings or inject an unavailable-model response. No evaluation token is supplied in submission materials. Release App Attest remains unverified.

## Dedicated handoff verification — November 29

A separately registered judge-only App Check credential passed token exchange. Using the same private configuration and that credential, one real iPhone 16 ordinary-hybrid check passed with zero failures: primary model available, explicit cloud consent, synthetic context-pressure fallback returning Gemini, and consent reset after relaunch. No forced-cloud flag or model/failure fixture was used. The private field initially held the prepared setup, but the credential and configuration were subsequently removed after reviewing the secrets prohibition; the dedicated token was revoked. This validates the provided access on the entrant device, not an independent judge installation. No new app features were added. Private evidence is retained locally in `Artifacts/own-project-device-nov29/JudgeHandoff.xcresult`; it is not published because Debug diagnostics may contain attestation material.
