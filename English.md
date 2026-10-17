# English quick start

Tuya Local is a Docker server and Tauri v2 desktop application sharing the same local camera engine and interface. The desktop launcher can run a bundled local server or connect to an existing server.

```sh
git clone https://github.com/timiliris/tuya-local.git
cd tuya-local
cp .env.example .env
# Set TUYA_HOST_IP to your Docker host LAN IPv4 address.
docker compose up -d --build
```

Open `http://127.0.0.1:18788/`, select the account region and scan the QR code with Tuya / Smart Life. Video and AI inference stay local; Tuya is still used for account login, wake-up, signaling and some commands.

The interface supports French, English, Dutch, German and Spanish, WebRTC with a local H.264 fallback, sentinel grid/rotation, camera settings and optional server-side object detection. Recognized battery cameras use passive AI analysis: it follows an existing local viewer and stops with it. Powered cameras may use continuous analysis.

Account sessions, device keys and optional event thumbnails stay in local data storage and are excluded from source control. The server has no built-in web login: keep default loopback bindings or restrict access through a protected trusted network.

See [Desktop application](Application-bureau), [Local AI](IA-locale), [Network and privacy](Reseau-et-confidentialite) and [Development](Developpement). The remaining wiki pages are currently maintained in French.
