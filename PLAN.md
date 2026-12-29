# Game hub plan

Dec 15, 2026 · @Venky

## Goal and decisions

Bring all 5 games under one hub website, one Firebase account and one bill, and earn from hub ads, game portals and a support button.

- **Hub name:** SquadPlay, at `squadplay.in` (bought 2026-12-21 on Spaceship).
- **Hub look:** a new style of its own, not Treasure Hunt's black and lime. English only.
- **Treasure Hunt:** keeps its own domain, treasurehuntgame.online. The hub card sends players there, and the game gets a "More games" button back to the hub.
- **Mafia:** uses your own copy, mafia-game-venky. Aditya has agreed to you earning from it. It goes on the hub and on CrazyGames.
- **Earning:** ads on the hub, publishing on game portals, and a support / donation button. No paid extras for now.
- **Databases:** every game on Firebase, one project per game, each able to move to the paid Blaze plan when it grows.
- **Code:** a GitHub repo per game plus a new hub repo, all under mpssvenkatesh.
- **Building:** in Claude Code, from any of your computers. GitHub is the single source of truth, and every push deploys to Firebase automatically through GitHub Actions, so no computer needs its own Firebase login.
- **Player accounts:** none for now (a name per room, as today); a shared login across games comes later.
- **Ownership:** one account, mpssvenkatesh2000@gmail.com, owns every Firebase project, every database and all hosting (the hub and every game, Treasure Hunt included). Vercel, GitHub Pages and Cloudflare are switched off once each game has moved.

## The games

Four of the five games move to Firebase; Treasure Hunt is already there.

| Game | Repo | Players | Hosting now | Database now | In the hub | Firebase plan |
| --- | --- | --- | --- | --- | --- | --- |
| Treasure Hunt | treasure-hunt (test), treasure-hunt-live | \~30, up to 100+ | Firebase | Firebase (treasure-hunt-b0bc0) | treasurehuntgame.online (own domain) | Blaze (paid) |
| Last Card | uno-multiplayer | 10–15 | GitHub Pages | Firebase, inside Bingo's project (bingo-friends-b52f6, path uno-rooms) | cards.squadplay.in | Spark (free), own project |
| Bingo | bingo-friends | small friend groups | Vercel | Firebase (bingo-friends-b52f6) | bingo.squadplay.in | Spark (free) |
| Name Place Animal Thing | name-place-animal-thing | friends, no player limit | Vercel | Firebase (name-place-animal-thing-9cba3) | npat.squadplay.in | Spark (free) |
| Mafia | mafia-game-venky | friend groups | Cloudflare | Cloudflare D1 (SQL) | mafia.squadplay.in + CrazyGames | Spark (free) |
| SHOW (added 2026-12-29) | show-game | 3–10 | Firebase | Firebase (show-squadplay) | show.squadplay.in | Spark (free) |

Last Card and Bingo share one Firebase project today, so they share its free limit of 100 players connected at once. Last Card moves to a project of its own. The older npat-frontend and npat-backend repos (April 2026) are an earlier version and stay out of the hub.

## Domains and links

One new hub domain holds the homepage and four game subdomains; Treasure Hunt stays on its own domain and links both ways.

| Address | What it shows | Where it is set up |
| --- | --- | --- |
| squadplay.in | Hub homepage: a card per game, support button, ads | Firebase Hosting, hub project |
| bingo.squadplay.in | Bingo | Firebase Hosting, Bingo project |
| cards.squadplay.in | Last Card | Firebase Hosting, Last Card project |
| npat.squadplay.in | Name Place Animal Thing | Firebase Hosting, NPAT project |
| mafia.squadplay.in | Mafia | Firebase Hosting, Mafia project |
| treasurehuntgame.online | Treasure Hunt (unchanged) | Firebase Hosting, existing live project |

- The hub's Treasure Hunt card opens treasurehuntgame.online.
- Every game gets a "More games" button back to squadplay.in.
- Old links (Vercel, GitHub Pages, Cloudflare) redirect to the new subdomains, then are switched off once friends use the new links.
- Domain bought at one registrar (Spaceship, like treasurehuntgame.online) so both renewals are in one place.

## Hosting and databases

One Firebase account, a separate Firebase project for each game, and one billing account linked only where needed.

- **Why separate projects:** each gets its own free quota, and a bug or traffic spike in one game can't take down another.
- **Free plan (Spark) limit to watch:** a Realtime Database allows at most 100 players connected at once, and this can't be raised on Spark. Blaze allows 200,000 per database.
- **Free hosting limit:** 360 MB of data transfer per day per project. Fine for small games; Treasure Hunt's 3D scenes need Blaze.
- **Only Treasure Hunt pays for now.** Its Blaze trial credit ends 2027-02-18, so link a payment method before then.
- **One payment card for all.** When another game grows past the free limits, link it to the same billing account. The bill shows the cost per game.
- **Budget alert:** set one in Google Cloud Billing (for example ₹500 a month) so you get an email before costs grow.
- **Mafia's database:** D1 is SQL and Firebase is not, so Mafia's database code must be rewritten for Firebase. This is the biggest piece of work in the plan.
- **Portal versions** use the same Firebase project and database as the hub version, with a separate path (hub/rooms and crazygames/rooms), so portal and hub players never land in the same room by accident. CrazyGames serves the game files; the database stays in your Firebase. Every game starts on the free plan, CrazyGames Basic Launch included. It moves to Blaze when its peak connections reach about 80 of the 100 free limit (shared by both versions), or before CrazyGames Full Launch.

## Earning

Three income streams, all running at once: hub ads, portal revenue share, and a support button.

| Stream | Where | How it pays | Rules |
| --- | --- | --- | --- |
| Hub ads | squadplay.in and treasurehuntgame.online | AdSense, including H5 Games Ads (by application) | One ad before and one after each game; none during play |
| Game portals | CrazyGames first, then others | Share of ad revenue from players on the portal | Only the portal's own ad SDK; usually no links to your site |
| Support button | Hub homepage and game end screens | Ko-fi or Buy Me a Coffee | Optional for players, nothing locked behind it |

**One codebase, several versions.** Each game gets a setting such as `platform = "hub"` or `"crazygames"` that switches which ad code loads and hides the "More games" button on portals.

**Portal fit:**

- **Last Card:** first portal test. Needs a "Quick play" button that puts strangers in a room.
- **Bingo, Name Place Animal Thing:** possible later, also need quick play.
- **Treasure Hunt:** hub only. India-focused topics and large friend groups. Mafia goes on CrazyGames too, with quick play so strangers can fill a game, since it needs at least a few players who stay for the whole round.
- **Poki:** only if one game clearly does well, because Poki usually wants web exclusivity for that game.

## Before building

Items 1–4 must be done before Phase 1; the rest can follow.

- [x] 1\. Check which Gmail owns bingo-friends-b52f6 and name-place-animal-thing-9cba3; add mpssvenkatesh2000@gmail.com as Owner if needed
- [x] 2\. Back up every database: Firebase Realtime Database → Export JSON (Bingo, Last Card, NPAT); `wrangler d1 export` for Mafia (Firebase ones done 2026-12-21 to Desktop/firebase-backups; old Cloudflare D1 still needs `wrangler login`)
- [ ] 3\. On both computers: Node.js LTS, Git, Python 3.10+, Firebase CLI (`npm install -g firebase-tools`); run `firebase login` once
- [ ] 4\. Check the workplace network allows github.com, firebase.google.com and \*.firebaseio.com
- [ ] 5\. Link a payment method to Treasure Hunt before 2027-02-18 and set a budget alert
- [ ] 6\. Write down every current live link (Vercel, GitHub Pages, Cloudflare) for redirects
- [ ] 7\. For each game: one-line description, screenshot, player count
- [ ] 8\. Tell friends that game links will change over the next few weeks
- [ ] 9\. Fix Treasure Hunt's teammate-wait crash (v1.4.1)

**Working routine (both computers, Claude Code):** pull before starting, commit and push when done; never leave work unpushed on one computer. Each push deploys to Firebase through GitHub Actions. Check each game's Realtime Database → Usage tab weekly.

## Roadmap

Five phases, one game moved at a time; old links keep working until each new one is tested.

**Phase 1 — Foundation**

- [ ] Link a payment method to Treasure Hunt before 2027-02-18
- [ ] Set a budget alert in Google Cloud Billing
- [x] Bring the Bingo and Name Place Animal Thing Firebase projects under mpssvenkatesh2000@gmail.com (add it as Owner, then remove the old account)
- [x] Create the hub's Firebase project and the hub repo
- [x] Set up GitHub Actions auto-deploy to Firebase, one game first as a test
- [x] Buy the hub domain (later; check the renewal price)

**Phase 2 — Hub page live**

- [x] Build the hub homepage: a card per game, support button, ad spaces
- [x] Connect squadplay.in to Firebase Hosting
- [x] Add About, Privacy and Contact pages (AdSense needs them)
- [ ] Set up Ko-fi or Buy Me a Coffee and add the button

**Phase 3 — Move the games**

- [x] Bingo: move hosting from Vercel to Firebase, connect bingo.squadplay.in
- [x] Last Card: move rooms out of Bingo's project into its own Firebase project, move hosting from GitHub Pages, connect cards.squadplay.in
- [x] Name Place Animal Thing: move hosting from Vercel to Firebase, connect npat.squadplay.in
- [x] Mafia: rewrite the database code from D1 to Firebase, deploy, connect mafia.squadplay.in
- [x] Add a "More games" button to every game, Treasure Hunt included
- [ ] Redirect old links, then switch off old hosting

**Phase 4 — Hub ads**

- [ ] Apply for AdSense on squadplay.in (Treasure Hunt's application is already in)
- [ ] Apply for H5 Games Ads
- [ ] Add one ad before and one after each game

**Phase 5 — First portal**

- [x] Add quick play (strangers matched into rooms) to Last Card
- [x] Add the `platform` setting and the CrazyGames SDK build (Last Card; ads wait for Full Launch)
- [ ] Submit Last Card to CrazyGames
- [ ] Review results, then decide on Bingo or Name Place Animal Thing next

## Risks

- **UNO trademark:** keep the name "Last Card" and your own card designs; never use "UNO" or its look on an ad-funded site or portal.
- **Mafia ownership:** the game was built with Aditya. Agree with him on earning from your copy before ads go on it.
- **No real-money prizes:** paid entry with cash prizes counts as gambling in most places, especially for Bingo. Keep every game free to play.
- **Copied assets:** only use artwork, sounds and fonts you're allowed to use; AdSense and portals reject games that don't.
- **Costs from a busy day:** the budget alert covers this; check Treasure Hunt's usage after big games.
- **Empty rooms on portals:** solo portal players leave if no one is there, so quick play must work before submitting.
- **Treasure Hunt's open bug:** the teammate-wait crash from the polish pack (v1.4.1 fix) should be fixed before more traffic arrives from the hub.

## Open questions

- What should the hub's new look be? (Style options to be shown before building.)
- What goes on the hub homepage besides the game cards and the support button?
- Ko-fi or Buy Me a Coffee, and which works best for payouts in India?
- What is the hub domain name? (Bought later.)
