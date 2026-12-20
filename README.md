# Odd Elf Out

A free Christmas party game for a big screen and phones. Each round everyone answers a festive question, and Santa secretly picks an answer too. **If you pick the same as Santa (or don't answer in time), you're on the naughty list.** The last elf standing wins.

It's one file, `index.html`. You don't need a server or an account. Phones connect straight to the host's browser over WebRTC, using the free public PeerJS broker to find each other.

## How to play

1. Open the site on a laptop or TV and press **Host on this screen**.
2. Guests scan the QR code, or go to the site and type the 4-letter room code. No app needed.
3. Press **Start the game** once at least 2 elves have joined. Space or Enter moves the game forward too.
4. Each round, players pick an answer on their phone and can change it until time runs out.
5. **The host is Santa** and secretly picks an answer every round:
   - press **1**–**4** on the host keyboard (nothing appears on screen except "Santa has chosen"), or
   - scan the small Santa QR code in the lobby on your own phone and pick from there.
   When time runs out the answers lock, and the round waits for Santa's pick.
6. The reveal shows Santa's pick and who picked what. Anyone who matched Santa, or snoozed, is out.
7. If everyone left would be knocked out, it's a **Christmas miracle** and nobody is out that round.

### Scoreboard
- Survive a round: **+1 point**. Win a game (last elf standing): **+5 points**.
- Scores add up over every game you play that night. The table shows points, wins and games played, plus a list of past winners. It's on the lobby and game-over screens, and each phone shows its own points and rank.
- Scores are saved in the host's browser, matched to each guest's phone. They survive a page reload or closing the tab, as long as you host from the same browser.
- After a reload the room keeps the same code, so phones reconnect on their own.
- **Copy scores** copies the table as text. **Reset scores** (tap twice) starts fresh.

### Other details
- 40 Christmas prompts. Rounds use 4 options while more than 6 players are left, then 3.
- Round timer: 10–45 seconds.
- Players who drop off (phone locked) reconnect on their own and keep their spot.
- People who join mid-game wait for the next game.
- The host can remove a player from the lobby with ✕.

## Putting it online (free)

Any static host works, because the whole game is `index.html`:

- **GitHub Pages**: Settings → Pages → deploy from branch, folder `/ (root)`. Free Pages needs a public repo, or a paid GitHub plan for a private one.
- **Netlify Drop** (app.netlify.com/drop) or **Cloudflare Pages**: drag the folder in.

The site must be served over HTTPS, which all of these do.

## Local testing

`python3 -m http.server 8080`, then open `http://localhost:8080`. To use your own PeerJS server instead of the public one, add `?ph=host:port` to the URL.
