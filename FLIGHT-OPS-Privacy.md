# Bandit Flight Ops

A Root app for flight simmers: a live flight board, a world map, group flights, logbooks with ranks, and real weather. It works with MSFS and any other sim.

It's separate from Bandit Bot, with its own folder, its own ID and its own token.

## Try it on your PC

1. In the Root Developer Portal, go to **My apps > New app** and name it. Copy its **ID**.
2. Unzip this folder. Open the folder that has `package.json` in it, click the address bar, type `cmd` and press Enter.
3. Run `notepad root-manifest.json`, replace `PASTE-YOUR-APP-ID-HERE` with the ID, and save.
4. In the portal, generate a **dev token** for this app. Then run these and paste the token in. `DEV_TOKEN=` should only be there once.

```
copy server\.env.example server\.env
notepad server\.env
```

5. Run these one at a time:

```
npm install
npm run build
npm run server
```

If `npm install` warns about blocked install scripts, run `npm install-scripts approve sqlite3 @rootsdk/dev-tools esbuild` and then `npm rebuild`.

6. When it says **Bandit Flight Ops is running**, leave that window open. Open a **second** window in the same folder and run `npm run client`. The app opens in your browser.

## Put it in your community

```
npm run package
npx rootsdk upload package --file ./rootapp-1-0-0.pkg --authToken auth_YOUR_TOKEN
```

Finish the app's **Listing** tab, release it, then add it from **Community settings > Apps > Add App**. Root gives it its own channel. Check its core price before you release it.

## How it works

- **File a flight** when you take off, and **Log landing** when you're down. Flights under 5 minutes don't count, and ones left open for 20 hours are dropped.
- **Positions are estimates** based on time and typical aircraft speed, unless you link VATSIM. Linked pilots show their real position, and their flights start and land by themselves. The feed is checked once a minute.
- **VATSIM layers:** two switches above the map show everyone flying on VATSIM and which controllers are online. Both start off, and they never touch your board, logbooks or rankings.
- **Tap any airport code** for its current weather.
- **Group flights** remind everyone who joined 15 minutes before.
- **Ranks:** Student, then Private at 5 hours, Commercial at 20, First Officer at 50, Captain at 100, Senior Captain at 250.
- Hours and landing rates people type in are on the honor system.

## Credits

Airports: OurAirports (public domain). Map: Natural Earth (public domain) and US Census data. Weather: US Aviation Weather Center. Live positions: VATSIM. Font: B612 (SIL Open Font License). For simulation only, never for real flying.
