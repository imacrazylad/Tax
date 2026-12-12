# AchillesTax (Paper 26.2, Java 25)

Daily tax, bounty on non-payers, tax pool, payment streaks, weekly top earner.
All plugin text is yellow.

## Commands
- `/tax` - your status, pay options, streak, tax pool, bounties, top 3 earners
- `/tax pay <diamond|iron|emerald>` - pay (names come from config.yml)
- `/tax top` - weekly top earners
- `/tax bounties` - active bounties
- `/tax reload` - reload config (permission `achillestax.admin`)

Permissions: `achillestax.use` (default true), `achillestax.admin` (op), `achillestax.exempt` (nobody; give to staff).

## Build
1. Install JDK 25 and Gradle (or open the folder in IntelliJ IDEA, which sets this up).
2. In this folder run: `gradle build`
3. The plugin is `build/libs/AchillesTax-1.0.0.jar`. Put it in your server's `plugins/` folder.
4. Install Vault plus an economy plugin (EssentialsX) for the weekly reward and streak money. Without them the tax and bounties still work.

## How it works
- The 24h timer counts ONLINE time only, so sleeping or being offline never costs you.
- New players are protected for 3 days. After the tax is due you get a 60 minute grace, then a bounty.
- Paying lifts a bounty and resets the timer. You can prepay up to 3 days.
- The bounty reward is paid in items taken from the tax pool, so it never makes items from nothing.
- Same-IP kills and repeat claims on the same player get no reward.
- Weekly winner = biggest balance GAIN over the week (measured from Vault balances).

## Test checklist (do this on a private server first)
1. Join as a new player: `/tax` shows status and yellow text.
2. Set `new-player-protection-days: 0` and `period-hours: 0.01`, `grace-minutes: 1`, `/tax reload`, join, wait: you should get the due message, then a bounty with glow.
3. Kill that player with a second account on a different IP (or set `block-same-ip: false`): reward comes from the pool.
4. `/tax pay diamond` lifts the bounty. Restart the server: data persists.
5. Put the config values back.
