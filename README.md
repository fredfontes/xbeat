# xbeat — Auto-DJ PWA para Spotify

PWA 100% client-side que lê uma playlist do Spotify via link, resolve os BPMs automaticamente (GetSongBPM + MusicBrainz/AcousticBrainz) e realiza transições contínuas usando captura de áudio da aba (`getDisplayMedia`) e processamento DSP em tempo real na Web Audio API.

## Como publicar no GitHub Pages
1. Extraia os arquivos (`index.html`, `manifest.json`, `sw.js`) na raiz do repositório.
2. Em **Settings → Pages**, selecione a branch `main` e a pasta `/ (root)` e clique em **Save**.
3. No [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), adicione a URL do seu GitHub Pages (com `/` no final, ex: `https://fredfontes.github.io/xbeat/`) em **Redirect URIs**.
