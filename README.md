# Wrack coach

A one-file web app for WoW Forever Affliction warlocks. Paste a Warcraft Logs link and it:

- analyzes your fight (Wrack ticks, full Wracks, why you cut channels, DoT uptime, idle time, misses, Life Taps, deaths)
- compares you with the five top-ranked Affliction warlocks on the same boss and difficulty
- checks gear spell power and hit, trinkets, and consumables against what the top players used
- gives a ranked list of fixes, tagged gameplay, gear and prep, or raid and fight
- saves each analysis in your browser so you can see your progress night to night

No server. Everything runs in the browser and talks to Warcraft Logs directly.

## Set it up for the guild (once, about 10 minutes)

1. **Host the file.** Create a free GitHub account, make a new public repository (for example `wrack-coach`), upload `index.html`, then go to Settings → Pages → Deploy from branch → `main` / root. Your app's address will be `https://YOURNAME.github.io/wrack-coach/`.
2. **Create a Warcraft Logs API client.** Sign in at https://forever.warcraftlogs.com/api/clients/ and click Create Client.
   - Name: anything, such as "Guild Wrack coach" (guildmates see this name when they sign in)
   - Redirect URL: your app's exact address from step 1, including the trailing `/`
   - Tick **Public Client** (this is what lets it work without a server)
3. **Put the client ID in the file.** Open `index.html`, find `const CLIENT_ID = '';` near the top of the script, paste the ID between the quotes, and upload the file again. The client ID is not a secret, so sharing it is safe.
4. Share the address with your guild's warlocks.

If you skip step 3, each person is asked for a client ID the first time they open the app.

## Using it

1. Click **Sign in with Warcraft Logs** (once a day or so).
2. Paste a report link, such as `https://forever.warcraftlogs.com/reports/LF8wcr6j9mC3vfHy?fight=8`.
3. Pick the boss fight and your warlock, then click **Analyze**. The first run on a boss takes 20–60 seconds because it also analyzes the top five. Their results are cached for 12 hours.

Progress history stays in your browser. Use **Copy backup** to save it, and **Restore backup** on another device.

## Limits

- Rotation advice assumes the Affliction Wrack Demonic Sacrifice rotation. Other warlock specs still get the comparison numbers, but the Wrack tips won't apply.
- Gear totals use WarlockSIM's item list. Items it doesn't know are counted as zero and flagged.
- Consumable checks match English buff names. Logs from other client languages may show them as missing.
- Gear only appears when the person who logged had advanced combat logging on.
- Warcraft Logs limits API use per hour. Analyzing many fights in a row can hit that limit; wait and try again.

To test it before hosting, run `python3 -m http.server 8000` in the folder and use `http://localhost:8000/` as an extra redirect URL on your API client.
