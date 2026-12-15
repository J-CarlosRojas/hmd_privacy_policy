# Privacy Policy

This Privacy Policy applies to **La Taquería VR** (the "Application"), developed by Jose Carlos Rojas Villarreal (the "Developer") operating under the name Hyper Mega Dev.

The Application is provided as a game experience and is intended for use "AS IS".

## Information Collection and Processing

The Application integrates the official **Meta Platform SDK** to provide platform features, including Meta Achievements and Global Leaderboards.

When users access these features through their signed-in Meta account, the Application processes certain information provided by Meta Platform services.

This information may include:

- **Meta User ID:** Used to identify the currently signed-in player and associate achievement progress and leaderboard entries with the correct account.
- **Display Name:** Retrieved from the Meta user profile and used to identify players in leaderboard entries. The Application also receives display names associated with other players appearing in leaderboard results. In the currently submitted version, display names may also appear in application debugging logs for diagnostic purposes. The Developer does not use these logs to maintain an independent user profile database or for advertising or behavioral tracking.
- **Leaderboard Scores:** Gameplay scores submitted to Meta Global Leaderboards and retrieved to display rankings and restore local gameplay statistics.
- **Achievement Information:** Achievement identifiers and unlock requests submitted through the Meta Platform SDK.

The Application uses this information exclusively to provide the corresponding Meta platform features.

The Meta User ID is held in application memory during execution to support authentication-related platform operations. In the version currently submitted for review, the authenticated user's Meta User ID and Display Name are also written to application debugging logs during the authentication process.

Display names and leaderboard information, including player rankings and scores, are processed in memory for leaderboard identification and presentation. Display names and associated leaderboard information may also appear in application debugging logs for diagnostic purposes.

These debugging logs are not used to maintain an independent user account or profile database, or for advertising, behavioral tracking, or marketing.

The Developer does not independently maintain a user account database or store Meta User IDs in the Application's local gameplay statistics files.

The Application does not request or retrieve profile pictures through the functionality implemented by the Developer.

## Meta Platform Features

### Achievements

The Application uses Meta Achievements through the official Meta Platform SDK.

When a player completes an achievement requirement, the Application sends an achievement unlock request to Meta. Meta associates the achievement with the authenticated user's account and manages its corresponding record.

### Global Leaderboards

The Application uses Meta Global Leaderboards to submit and retrieve gameplay scores.

The Application currently uses the following leaderboards:

- **NOCTURNA_TACOS:** Records the player's taco preparation score.
- **FORTUNA_TAQUERA:** Records the player's gameplay earnings score.

The Application submits scores to Meta and retrieves leaderboard entries, including player display names, rankings, and scores.

Leaderboard information is also used to recover local gameplay statistics if the locally stored values are lower than the corresponding scores maintained by Meta.

Meta manages the global leaderboard records through its platform services. The Developer does not operate an independent leaderboard server.

### Deep Linking

The Application has requested the Deep Linking platform feature through Meta Data Use Checkup.

The current Application implementation does not include a custom deep-link handling system or independently process destination parameters or deep-link launch information for gameplay.

Any platform-level processing associated with Meta's Deep Linking feature is handled through Meta's platform services and is subject to Meta's own privacy policies.

## Local Data Storage

The Application stores gameplay statistics locally on the user's device to preserve progress between play sessions.

These statistics may include:

- Total tacos prepared and individual taco types.
- Completed shifts.
- Gameplay earnings and penalties.
- Customers lost during gameplay.
- Statistics associated with individual game modes or taquería types.

This information is stored in local application files on the device.

The Developer does not transmit these local gameplay statistics to an independently operated external server.

Local gameplay statistics are separate from Meta Achievements and Global Leaderboard records.

The Application may use leaderboard scores retrieved from Meta to restore certain local statistics. The recovered values are then stored locally on the device.

## Hand Tracking and Controller Input

The Application supports two interaction methods: Meta Quest hand tracking and Touch controllers.

Hand tracking is used to allow players to interact naturally with objects and interfaces within the game.

Hand tracking and controller input are processed through the device's operating system and supported platform features to enable gameplay.

The Developer does not independently collect or store raw hand tracking data, biometric information, or controller movement data.

The Application does not access or record microphone audio.

## Third-Party Services

The Application uses the following third-party technologies and services:

- **Meta Platform SDK:** Used to authenticate the signed-in platform user and integrate Meta Achievements and Global Leaderboards.
- **Meta Quest Platform:** Provides the device environment, account authentication, platform services, hand tracking, and controller input.
- **Unity:** Game engine used to develop the Application.

Meta may process account, profile, device, and platform information according to its own privacy policies and terms.

For more information, please review:

- Meta Privacy Policy: https://www.meta.com/legal/privacy-policy/
- Unity Privacy Policy: https://unity.com/legal/privacy-policy

The Developer does not operate external servers or use additional third-party advertising, analytics, behavioral tracking, or data-processing services within the Application.

## Data Retention and Deletion Requests

The Developer does not maintain an independent database of Meta user accounts, profile information, achievements, or global leaderboard records.

The Meta User ID is used temporarily during application execution and is not stored in the Developer's local gameplay statistics files.

Gameplay statistics stored locally remain on the device until the Application's local data is cleared or the Application is uninstalled, subject to the platform's storage and backup behavior.

**All users may request the deletion of personal information processed or stored by the Developer.**

To submit a deletion request:

1. Send an email to **j.carlosrojas@outlook.com**.
2. Use the subject line **Data Deletion Request – La Taquería VR**.
3. Include the name of the Application and a description of the information you would like deleted.
4. The Developer may request reasonable information to verify the request and identify the relevant data. Users should never provide their Meta account password or authentication credentials.

The Developer will review deletion requests and delete applicable personal information under its control without undue delay, subject to applicable legal requirements.

The Developer cannot directly modify or delete achievement records, global leaderboard entries, or other account information independently maintained by Meta through its platform services.

For information managed by Meta, users may also submit a request through Meta's privacy controls and support channels:

https://www.meta.com/legal/privacy-policy/

If a request concerns information exclusively maintained by Meta, the Developer will explain the appropriate process for contacting Meta.

Users may also delete locally stored gameplay statistics by clearing the Application's local data through the device settings or uninstalling the Application.

There is no fee for submitting a deletion request.

## Children's Privacy

The Application is not specifically directed toward children under the age of 13.

The Developer does not knowingly collect personal information directly from children.

The Application relies on the Meta Quest platform and its account requirements. Any information processed by Meta is subject to Meta's own policies and age-related requirements.

If you believe that personal information has been provided to the Developer in connection with the Application, please contact us using the information below.

## Security

The Developer takes reasonable measures to minimize the collection and handling of user information.

Meta Platform features are accessed through the official Meta Platform SDK.

Gameplay statistics are stored locally on the user's device. The Developer does not maintain external servers or independent user databases for the Application.

However, no method of electronic storage or transmission can be guaranteed to be completely secure.

## Changes to This Privacy Policy

This Privacy Policy may be updated from time to time to reflect changes to the Application, its features, or applicable requirements.

Any changes will be reflected on this page.

**Effective date:** 2026-12-15

## Contact Information

If you have any questions, concerns, or requests regarding this Privacy Policy or the Application, please contact:

Jose Carlos Rojas Villarreal, operating as Hyper Mega Dev.  
Email: j.carlosrojas@outlook.com