# xBeat — Auto-DJ Underground PWA

> O **xBeat** é um PWA *client-side* de Auto-DJ construído com **Web Audio API**, **Spotify Web Playback SDK (OAuth PKCE)** e **YouTube IFrame API** que analisa BPM, tom harmônico (roda Camelot) e curva de energia via ReccoBeats/Sonovault para reordenar playlists automaticamente e executar crossfades dinâmicos por compassos (3–12s) com *bass swap* por filtro *high-pass*, atenuação espectral anti-vocal e camadas rítmicas sincronizadas por `playbackRate` via Freesound API v2.

**Acesse ao vivo:** https://fredfontes.github.io/xbeat/

---

## Principais Recursos

- **Fontes de mídia:** Reprodução direta de playlists do **Spotify** (OAuth PKCE + Web Playback SDK) e **YouTube** (IFrame Player API), com paginação completa de playlists e até 100 faixas por fila.
- **Sequenciamento inteligente estilo DJ:** Reordenação automática da playlist combinando andamento (**BPM**), compatibilidade harmônica (**Roda Camelot** `1A`–`12B`) e **curva de energia em Arco de Pista** (*Warm-up → Pico → Cooldown suave*), além de alavanca **SHUFFLE** inteligente compatível com crossfade e salto direto por duplo clique.
- **Motor de transição DSP:**
  - Duração guiada por compassos (4–8 compassos entre **3s e 12s**, com fallback de 12s).
  - Presets automáticos **`FADE`** e **`RISE`** com *bass swap* real (*high-pass* dedicado na faixa saindo) e proteção espectral contra vocal sobre vocal.
  - Pool anti-repetição de loops, grooves, risers e impactos de pista via **Freesound API v2** sincronizados dinamicamente ao BPM, com fallback sintético em Web Audio API.
- **Cabine física interativa:** Pratos de vinil com arte do álbum girando no rótulo central, displays LED **7-segmentos** de BPM/tom, potenciômetros rotativos (`VOL A` / `VOL B`), *VU meters* calibrados, scratch bidirecional no Vinil B e 3 slots de gravação limpa (`REC 1`–`REC 3`).
- **PWA offline-ready:** Service Worker com estratégia *network-first*, limpeza automática de cache no login e neve sazonal ativada automaticamente todo mês de dezembro.
