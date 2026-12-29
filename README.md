# SABI BALLER 2
Feature 1: home screen in a Nigerian village. Feature 2: Exhibition Match setup, offline and private online rooms.

## Run everything (game + multiplayer server)
    npm start          (Node 18 or later, no packages to install)
Open http://localhost:8080. On the same Wi-Fi, phones can use http://YOUR-COMPUTER-IP:8080

## Put it online free (Render)
1. Unzip, and upload the CONTENTS of the folder to a new GitHub repository (package.json at the top).
2. render.com > New > Web Service > choose the repository.
3. Runtime: Node. Build command: npm install. Start command: npm start. Instance: Free.
4. Open the https address Render gives you.
A free service sleeps after 15 minutes without traffic and takes about a minute to wake.
Restarting the server removes all rooms. Netlify can host the pages but NOT the multiplayer server.

## Test online play
1. Phone A: Match > Online Friends > Create Room > Share.
2. Phone B: open the link (or Join Room and type the code).
3. Pick clubs, both tap I'm Ready, host taps Start Match.

## Server tests
    npm test

## Not built yet
Football gameplay, AI, match clock, in-match synchronisation (the server can relay `sync` messages but the game sends none), accounts.
Club badges and kits are original placeholders. Using real club names in a published game may need licences.

## Structure
    server/            server.js, websocket.js, rooms.js
    js/match/          match screens, kit preview, line-up
    js/net/client.js   connection and reconnect
    js/data/clubs.js   club list (shared with the server)
    js/core, js/scene, js/ui, js/loaders, css, assets
