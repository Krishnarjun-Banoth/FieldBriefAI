# Judge setup and access — entrant-owned backend verified

Supported target: iPhone with iOS 26+ and Apple Intelligence supported, enabled, and downloaded; English interface. Development evidence used iPhone 16 / iOS 26.5 and Xcode 27.1 RC. Simulator UI runs do not prove real on-device inference.

## Source setup

1. Clone the public source repository. Founder approved publication on November 27. Install Xcode and XcodeGen. Run `xcodegen generate` and select your development team in Xcode for the app and test targets.
2. For the Firebase AI Logic runtime path, add your Firebase iOS configuration privately at `FieldBriefAI/Configuration/GoogleService-Info.plist` (create the folder if needed), for bundle ID `com.chimja.fieldbriefai`. Rerun XcodeGen after adding it.
3. Configure Firebase AI Logic and App Check using an authorized project. Debug builds use debug attestation; register the generated token privately in Firebase Console. Do not post credentials or tokens in the repository or submission. Release App Attest is not verified by the Debug test evidence.
4. The entrant now funds an independent Firebase project, `chimja-fieldbriefai`. On November 29, both real local generation with cloud off and ordinary Gemini fallback after explicit consent passed on iPhone 16 using this project. Judges should not enable personal billing to evaluate this entry. Firebase configuration and App Check registration are required for a judge build; arrange authorized private provisioning with the entrant. No credentials are embedded in public source. Without Firebase configuration, generation is blocked; saved-history features remain accessible.
5. Run core tests with `swift test --build-system native`. Run UI checks selectively; cloud tests make real calls when enabled.

## Private entrant-funded access handoff

The saved Devpost draft's **Testing instructions or credentials** field now contains the entrant-owned Firebase iOS configuration and a dedicated, registered judge-only App Check debug credential. Devpost labels this section private to judges and organizers, rather than part of the public project page. Nothing from that private field belongs in the public repository. The entry remains a draft; this is prepared access, not confirmation that a judge has received or installed it.

1. Obtain the private configuration and evaluation credential from that judge-only field. Save the configuration at `FieldBriefAI/Configuration/GoogleService-Info.plist`, then run `bash scripts/open_in_xcode.sh` to generate the project and preserve pinned dependencies.
2. Select your development signing team for both targets. Keep the app bundle identifier `com.chimja.fieldbriefai`. Use a compatible physical iPhone with Apple Intelligence ready. No app-user login or Firebase administrator account is needed.
3. In Xcode's scheme **Run > Arguments > Environment Variables**, enable `FIRAAppCheckDebugToken` with the private evaluation value. Run a **Debug** build. This dedicated token is already registered; no judge-owned paid project or additional registration is required for it.
4. Start with cloud fallback off and fictional notes. After explicitly granting cloud consent, the app still prefers on-device inference; permission does not force Gemini. The result displays the actual route.
5. For the deliberately authorized ordinary-fallback UI test, use `testHybridFallbackAfterRealLocalContextFailure`. Supply `FIELDBRIEF_RUN_LIVE_CLOUD=1` and `FIELDBRIEF_APP_CHECK_DEBUG_TOKEN` with the supplied token in the **Test** environment. This test exercises synthetic context pressure with a real available primary model, asserts Gemini output, and verifies consent reset. A skipped test is not a pass.
6. Keep the evaluation credential private. It authorizes app evaluation API usage, not administration, and can be revoked separately from maintainer credentials. Never disable App Check, alter API-key restrictions, post tokens publicly or enable personal billing to work around an error. Contact **krishnarjun@chimja.com** privately with setup errors, excluding tokens.

No Google login credentials or maintainer App Check token are distributed. Independent judge installation is not yet observed. No TestFlight/App Store distribution is supplied, and Release App Attest is not certified by the Debug evidence. The prepared private setup removes the mandatory contact-and-register step for the supplied evaluation token, but does not guarantee future uptime.

## Review task

Use fictional sites and notes. Save a first visit containing an open filter task; return to that site, enable comparison, and enter a clear filter-completion note. Review the brief and evidence, save the second visit, then explicitly confirm the candidate. Reopen the site and inspect history and the saved report. Try an uncertain note and confirm no follow-up is automatically closed. Export a private backup before any restore, because restore replaces history.

## Organizer clarification received November 27

Devpost Credits confirmed that Sprint 3 accounts/projects are deleted after Monday, November 30; they cannot be extended and there is no separate evaluation arrangement. The organizer says judging access should use the entrant's own project and that judges are not required to run it. The recorded demonstration therefore preserves the actual live hybrid evidence, while the repository supplies the independently buildable local application and Firebase setup instructions.

[Main product demonstration](https://youtu.be/dhCNSl4RlGE) and [optional 1:17 hybrid execution walkthrough](https://www.youtube.com/watch?v=4HdksojeCDQ).

## Current judging arrangement — November 29 update

The entrant-owned project is active with paid Gemini access, ₹500 prepaid credit at setup, auto-reload off, and a ₹1,000 experimental monthly project cap. Two iPhone tests passed on this project: actual on-device inference with cloud off and ordinary hybrid fallback after explicit consent, followed by consent reset after relaunch. The fallback input was synthetic context-pressure data; it is not a broad reliability benchmark. App Check remained enabled using a private registered development token.

The organizer's temporary project is no longer required for the verified own-project flow. Both published videos accurately show earlier genuine execution on the organizer project; they are not recordings of the new backend. The entrant intends to maintain their own backend through December 16 at 2 PM Pacific (December 17 at 3:30 AM IST). Future availability is subject to credit, quotas, operational monitoring and the monthly cap; it is not guaranteed by one passing test. The cap resets monthly and can have delayed overages.

No TestFlight/App Store distribution is supplied. Independent judge installation is not yet observed; dedicated private App Check provisioning is prepared in the saved judge-only field. This source revision includes the Firebase-only inference compliance correction. The dedicated judge credential passed App Check authentication and a real iPhone ordinary-hybrid test on November 29. Final submission remains on hold for founder approval.

Never publish the temporary login, own-project debug token, payment information, or private configuration. The source has a documented configuration requirement; a judge's self-provisioned paid account is not a substitute for entrant-provided access.

## Maintainer live-test safeguard

Live cloud UI tests skip by default. To run them deliberately on an approved test project, supply `FIELDBRIEF_RUN_LIVE_CLOUD=1` and the private `FIELDBRIEF_APP_CHECK_DEBUG_TOKEN` in the XCTest runner's environment. The test forwards the token as `FIRAAppCheckDebugToken` only to the app process. Keep the token and any generated xctestrun file private; do not commit them. `testOptInGeminiGeneration` exercises direct cloud after consent; `testHybridFallbackWhenLocalUnavailable` uses the ordinary hybrid path and skips if the local model is available. Neither a skip nor a backend-only HTTP success proves the full fallback journey.

The additional `testHybridFallbackAfterRealLocalContextFailure` supplies high-token fictional inventory notes within the character limit. It uses an available real primary model and the normal hybrid session; its Gemini route passed on iPhone November 27. It does not change device settings or inject an unavailable-model response. The supplied evaluation token must be configured privately in each judge's launch environment; Release App Attest remains unverified.

## Dedicated handoff verification — November 29

A separately registered judge-only App Check credential passed token exchange. Using the same private configuration and that credential, one real iPhone 16 ordinary-hybrid check passed with zero failures: primary model available, explicit cloud consent, synthetic context-pressure fallback returning Gemini, and consent reset after relaunch. No forced-cloud flag or model/failure fixture was used. The saved private Devpost field was read back and matched the prepared setup, with only a trailing newline removed by the server. This validates the provided access on the entrant device, not an independent judge installation. No new app features were added. Private evidence is retained locally in `Artifacts/own-project-device-nov29/JudgeHandoff.xcresult`; it is not published because Debug diagnostics may contain attestation material.
