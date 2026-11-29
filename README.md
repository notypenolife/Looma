# Looma

A boarding community companion with personal Loomas, tasks, rewards and shared staff tools.

**[Open Looma](https://looma-boarding-community.c-yang81890.chatgpt.site/) · [Sign in](https://looma-boarding-community.c-yang81890.chatgpt.site/account/)**

## Community access

Membership is invitation-only. The community administrator manages student and staff invitations, pending invitations, account access and roles. Invitees use their private link and choose a separate Looma password. Invitations do not depend on an email being delivered.

Joined, active students appear in task assignment and daily room-check rosters. Leaderboards and competitions include eligible students who opt in. Staff access is checked by the database; students cannot grant themselves staff permissions.

The current community is configured for up to 500 students and 50 staff, plus its administrator. Lists are paginated. An isolated database benchmark used 500 synthetic students and 30,000 tasks; this is not a guarantee of 500 simultaneous users.

## Hosting and source

The current application is published at the link above and uses Supabase Auth, PostgreSQL and authenticated Edge Functions. Older GitHub Pages bookmarks redirect to the current site while preserving their route. Previously shared localhost invitation links must be replaced with fresh links from Community members.

`Looma-source.zip` is an earlier archived release, not the source of the current hosted version. Current source and setup documentation are maintained in the Looma workspace and its connected Sites source repository. The Pages workflow only preserves old bookmarks.

No passwords, private invitation tokens, student records or service-role keys belong in this public repository. Live AI remains disabled; school approval, privacy processes, email recovery and ongoing operational monitoring remain deployment responsibilities.
