# Développement

## Arborescence

- `src/` : serveur Python partagé, réglages et IA.
- `web/` : interface commune au navigateur et à l’application bureau.
- `vendor/tuya-ipc-terminal/` : moteur Go corrigé.
- `vendor/nanodet/` : implémentation d’inférence sous Apache-2.0.
- `desktop/` : lanceur Tauri v2 et entrée du serveur embarqué.
- `scripts/` : construction du serveur bureau et publication du wiki.
- `tests/` : tests Python, JavaScript et tests Go dans le moteur.
- `wiki/` : sources de ce wiki, versionnées avec les changements.

Le serveur expose la même API pour Docker et l’application bureau. Le lanceur natif contrôle uniquement le serveur qu’il a démarré. Les fenêtres connectées à une URL serveur n’obtiennent aucune capacité native.

## Tests

```sh
python -m unittest discover -s tests -p 'test_console*.py'
node --test tests/*.cjs
cd vendor/tuya-ipc-terminal
go test -race ./pkg/rtsp ./pkg/webrtc ./pkg/tuya
```

Dans `desktop/`, `npm ci` puis `npm run check` vérifient le code Rust. La compilation des paquets se fait sur chaque système natif, avec le serveur embarqué préparé au préalable.

L’ancienne GUI Tkinter, VLC embarqué, les installateurs Inno Setup et les modes HLS/archive du projet d’origine ont été retirés de la branche active. Les licences de code conservé restent dans le dépôt. L’historique permet de consulter l’ancien fonctionnement.
