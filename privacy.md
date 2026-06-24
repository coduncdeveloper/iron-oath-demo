# Iron Oath Privacy Notice

Last updated: June 11, 2026

Iron Oath collects the minimum account data needed for optional friends-launch accounts, profiles, run telemetry, and leaderboards.

## What Is Collected

- Email address through Supabase Auth (email sign-in), or your SteamID and public Steam persona name when signing in through Steam.
- Username.
- Optional bio.
- Avatar choice.
- Signed-in run outcomes and run summary data, including oath, outcome, map reached, duration, scars, mastery threshold, daily challenge date, and completion time.

Anonymous guest play stays local in your browser and does not post run telemetry.

## What Is Public

Leaderboard and profile surfaces may show:

- Username.
- Bio.
- Avatar.
- Run stats and recent run summaries.

Email addresses are not shown publicly.

## Retention

Account data is retained until the account is deleted. Local guest saves, local run history, settings, and unlock progress remain on the browser unless you explicitly clear local data during the deletion flow or clear browser storage yourself.

## Processor

Supabase processes authentication, profile rows, run records, daily seeds, and leaderboard views. Steam sign-in is handled through Valve's Steam OpenID service; the game receives only your public SteamID and persona name from Valve — never your Steam password or payment details.

## Export And Delete

Signed-in users can open Account Settings from the game to export their profile and run data as JSON. The same screen provides account deletion.

Deletion removes the public profile row and signed-in run records for the current account. The game also attempts to delete the Supabase Auth user row through the configured database function. If the project does not permit Auth user deletion from that function, contact the owner for final Auth user removal.

## Contact

Contact: gcduncan09@gmail.com
