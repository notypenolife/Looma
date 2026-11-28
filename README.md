# Looma

A personalised boarding-school companion with original animated Loomas, homework, missions, reward chests and fictional staff tools.

**[Open Looma](https://notypenolife.github.io/Looma/) · [Sign in & save](https://notypenolife.github.io/Looma/account/)**

## Real accounts, a small database

Supabase Auth and PostgreSQL now save each account’s companion, approved memories, homework, missions, chests, inventory, preferences and fictional staff simulation across devices. Signed-out visitors can still explore the original browser-only demo. New accounts start fresh rather than importing a shared browser’s demo data.

All school names and records remain fictional. No bedroom photos, file contents or conversations are uploaded. The staff switch opens **your own simulation**; it does not grant real staff privileges. The reward economy is simulated, with no real money or authoritative school awards. Live AI remains disabled.

## Companions and rewards

Original SVG companions have individual first-person voices, expressions and articulated actions. Earned chests use five taps and the original published odds. Upgrades now have a stronger anticipation beat, expanding rarity rings, a tier-change banner, flying fragments and a prize that leaps from the chest. Void and diamond have their own effects. Replay only replays the reveal; it never grants another reward. Reduced-motion preferences are respected.

## Run locally

```sh
npm ci
cp .env.example .env.local
# Add your Supabase URL and browser-safe publishable key to .env.local.
npm run dev
```

Open http://localhost:3000/Looma/. The portable repository uses `/Looma` as its GitHub Pages base path. For a root-domain deployment, change `basePath` in `next.config.ts`.

```sh
npm test
npm run typecheck
npm run lint
npm run build
```

The public build is static. Supabase handles authentication and enforces ownership in the database; GitHub Pages never handles secret keys. Real server-side AI and authoritative school workflows will require a server-capable deployment in a later stage.

## Database and owner setup

See the accounts-and-database guide inside [the downloadable source](Looma-source.zip) for schema, saving behaviour, limitations, tested access controls, email configuration and the steps before a school pilot. The schema has already been applied to the owner’s looma-dev project. Do not run it blindly over an existing database.

Only `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` are used. These are browser-safe settings, protected by owner-only RLS. Never add a service-role key or an OpenAI key to public variables.

Configure Supabase’s Site URL and allowed redirects for the published account page. Keep email confirmation enabled. The built-in mail service has restrictions; the owner must configure a verified sender before inviting general testers. Production school memberships, shared records, staff permissions, retention and server-controlled rewards are a future stage.

## Source and publishing

`Looma-source.zip` contains the complete portable application source and reviewed static `out/` build. The existing read-only-checkout Pages workflow publishes that build. It cannot push changes to this repository. Replace the reviewed archive to publish an update; editing source alone does not rebuild the deployment.

43 domain tests pass. Live Supabase Auth and REST tests verified real sign-in, save, fresh-session retrieval, owner isolation and stale-save rejection with a disposable fictional fixture. Database security and performance advisors returned no findings when checked. This is not a production security certification.

Original characters and branding remain all rights reserved unless the owner adds a license.
