# Grey-Box
The place to hold Grey-Box work for before it's ready to be held on the official Grey-Box Github.

# Server
https://github.com/DylanZimmer/gb_server

# Server Frontend
https://github.com/DylanZimmer/gb_server_frontend

# Updated Codex
https://github.com/DylanZimmer/Codex_Tmp


What this is
Grey-Box boxes run our apps, starting with Codex, in places that may have little or no internet. Each app needs data to stay current. For Codex, that's drug and condition names, local brands, and translations. Until now, each app fetched and processed that data on its own.

This project moves that work to one central place and gives each box a single, secure way to get its updates.

Server (gb_server): runs centrally. It pulls data from outside sources (DrugBank, RxNorm, ICD-11, SNOMED), links it, manages translations and their review, and builds small packs: one per language and one per country. It also has an admin page showing every box, what it has installed, and when it last synced.
Server Frontend (gb_server_frontend): runs on every box, next to the apps. It's the box's single connection to the server. It's where the box's choices are made (which country and languages it needs), and it fetches only those packs and installs them into each app. Each product is added as its own sync target. Codex is the first.
Updated Codex: Codex changed to take its data from the Server Frontend instead of fetching it itself.
Why it exists
Less work on the box. Fetching, linking and translating happen once on the server, not on every box. A box only downloads what it needs: a box in Ukraine gets Ukrainian names and brands, and nothing for Kenya.
One button. Users shouldn't have to find, download or copy files to update a product. With a connection, syncing is a button press. Without one, the box keeps working with what it has.
One way in for every product. Codex is first, but the same server and Server Frontend are meant to update our other products too.
Secure by default. The server is only reachable on our Tailscale network. Boxes enroll themselves when first set up, and each box's key works only from that box. Apps on a box accept updates only from that box's Server Frontend.

See each repository's README for setup and details.
