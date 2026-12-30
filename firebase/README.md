# Beat Cafe Firebase migration (not deployed)
Use a separate Firebase project, never change the Looprise homepage project. 
Keep registration closed until privacy operator/contact/retention policy and consent wording are approved, App Check and access controls are enforced, and public/admin flows are tested.
1. Create a dedicated project and register a Web app. Use the Spark plan unless the owner separately authorizes billing.
2. Enable Firestore and Email/Password authentication; create one administrator account and obtain its UID. The label admin maps to that account. Do not store its password in public source. Firebase requires at least six characters; use a unique strong password, not 1234.
3. Enable anonymous auth only if the owner accepts the limitations of this prototype. Replace REPLACE_WITH_BEAT_CAFE_ADMIN_UID with the verified administrator UID. Deploy rules. No public list/get/update/delete access is granted to registrations.
4. Configure App Check enforcement before opening; consider a server-mediated registration endpoint and rate limiting before public traffic. Anonymous auth and Firestore rules alone cannot prevent determined automated submissions or membership inference from duplicate attempts. Do not collect real phone numbers until those risks and the privacy policy are reviewed.
5. Create settings/public with open=false, consentVersion, operator, contact, privacyUrl. It contains public configuration only.
6. Wire and test the landing and admin pages using the new project web app config. Keep GitHub Pages preview closed until these tests pass. This directory is a starter schema, not a deployed backend.
