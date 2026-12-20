# Odd Elf Out

A free Christmas party game for a big screen and phones. Each round everyone answers a festive question, and Santa secretly picks an answer too. **If you pick the same as Santa (or don't answer in time), you're on the naughty list.** The last elf standing wins.

It's one file, `index.html`. You don't need a server or an account. Phones connect straight to the host's browser over WebRTC, using the free public PeerJS broker to find each other.

## How to play

1. Open the site on a laptop or TV and press **Host on this screen**.
2. Guests scan the QR code, or go to the site and type the 4-letter room code. No app needed.
3. Press **Start the game** once at least 2 elves have joined. Space or Enter moves the game forward too.
4. Each round, players pick an answer on their phone and can change it until time runs out.
5. The reveal shows Santa's pick and who picked what. Anyone who matched Santa, or snoozed, is out.
6. If everyone left would be knocked out, it's a **Christmas miracle** and nobody is out that round.

### Who is Santa?
- **Random**: the North Pole picks for you.
- **A person on a Santa phone**: scan the small Santa QR in the lobby privately. That phone picks each round and is never eliminated. If Santa doesn't pick in time, the pick is random.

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
