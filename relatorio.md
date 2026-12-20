# Relatório do Projeto: xBeat (Auto-DJ Underground PWA)

**Versão atual:** `v1.56`  
**Repositório / Base:** `fredfontes/xbeat` (`https://fredfontes.github.io/xbeat/`)  
**Data de referência:** 14 de dezembro de 2026  

---

## 1. Visão Geral do Produto
O **xBeat** é um Progressive Web App (PWA) *client-side* de cabine Auto-DJ com estética techno/underground, pratos de vinil giratórios, mixer central com *VU meters* calibrados por *headroom* logarítmico e fila única abaixo da cabine. A aplicação opera no navegador utilizando **Web Audio API**, **Spotify Web Playback SDK (PKCE)**, **YouTube IFrame Player API** e **Service Worker** para cache offline e execução em tela cheia.

---

## 2. Arquitetura e Stack
- **Frontend:** HTML5, CSS3 e JavaScript puro (sem dependências de *build* obrigatórias no *client*).
- **Tipografia:** *Space Grotesk* para interface e *JetBrains Mono* para displays numéricos, BPMs, tempos e controles técnicos.
- **PWA & Assets:** `manifest.json`, `sw.js`, `logo.svg`, `icon-192.png`, `icon-512.png`, `og-image.png` e `./scratch.mp3`.
- **Áudio & DSP:** `AudioContext`, `AnalyserNode` (espectro e *RMS* pré/pós-roteamento), `BiquadFilterNode`, `DelayNode`, `WaveShaperNode`, `DynamicsCompressorNode` (*Master Limiter*) e `ScriptProcessorNode` para *ring buffer* e *pitch-scrubbing*.
- **Fontes de Mídia & BPM:**
  - **YouTube:** Acesso direto via URL de playlist (`?list=...`) e reprodução pelo **YouTube IFrame Player API**.
  - **Spotify:** Autenticação OAuth PKCE (`REDIRECT_URI` dinâmico baseado na origem/caminho atual) e reprodução via **Spotify Web Playback SDK**.
  - **Resolução de BPM:** Cascata com cache local (`xbeat_bpm_cache`), *ReccoBeats*, *Sonovault*, *AcousticBrainz* e *fallback* determinístico.

---

## 3. Fluxo de Login e Seleção de Playlist (`v1.36` – `v1.39`)
- **Modal de bloqueio inicial (`v1.36` – `v1.41`):** Abre primeiro em um navegador novo quando não há sessão/modo salvo no `localStorage`. Aba renomeada para **Setup Spotify** e limpeza automática de cache/Service Worker ao clicar em **SPOTIFY CONECTADO**, ao abrir a modal e ao clicar em **Ligar setup Spotify**.
- **Alavanca `SHUFFLE` inteligente (`v1.49`):** Posicionada no mixer central entre `VOL A` e `REC + FX`. Quando ativada (`SHUFFLE ON`), sorteia a próxima música sem repetir faixas já tocadas no ciclo, priorizando candidatas compatíveis para crossfade DJ (BPM próximo, tom vizinho/relativo na roda Camelot e delta de energia suave).
- **Duplo clique na playlist (`v1.48`):** Dar 2 cliques em qualquer faixa da fila salta diretamente para essa música mantendo a ordem atual da playlist e continua tocando as próximas normalmente (clique simples continua definindo a próxima faixa).
- **Ordenação inteligente estilo DJ (`v1.42`):** Durante a análise (ReccoBeats / Sonovault / AcousticBrainz), o app extrai **BPM**, **tom harmônico em notação Camelot** (`1A`–`12B`) e **energia** (`0–100%`), reordenando a playlist automaticamente para alinhar BPM, tons vizinhos na roda Camelot (`6A → 5A / 7A / 6B`) e **curva de energia em Arco de Pista** (*Warm-up → Pico → Cooldown suave*).
- **Fallback de dispositivo Spotify (`v1.41`):** Quando `webDeviceId` ainda não está pronto, busca `/v1/me/player/devices` automaticamente para localizar o `xBeat Auto-DJ Web Player` ou o dispositivo ativo.
- **Duas opções de entrada na modal:**
  1. **Playlist do YouTube:** Botão principal **Ligar setup com Youtube**; entra direto na cabine carregando a playlist informada sem exigir chaves do Spotify.
  2. **API do Spotify:** Permite inserir o *Spotify Client ID* e autenticar via PKCE. O botão de ajuda (`i`) fica alinhado na mesma altura da label `SPOTIFY DEV API KEY` sem deslocar o layout, exibindo o passo a passo e a *Redirect URI* copiável ao ser clicado.
- **Barra de playlist na cabine:**
  - **No modo YouTube:** O *select* de playlists do Spotify é substituído pelo botão **Playlist do Spotify**, que reabre a modal posicionada na aba de chaves do Spotify.
  - **No modo Spotify:** O campo de URL aceita tanto links de playlists do **Spotify** quanto do **YouTube**.

---

## 4. Motor de Transição e Áudio (`v1.43` — Crossfade por Compassos 3–12s + Bass Swap + Anti-Vocal + Freesound)
- **Duração guiada por BPM/compassos (4 a 8 compassos, 3s a 12s; fallback 12s):** Calcula `barSec = 240 / midBpm` e escolhe 4 ou 8 compassos entre **3s e 12s** (com fallback automático de **12s** se não houver BPM válido).
- **Corte de graves da faixa que sai (Bass Swap real):** Filtro `highpass` dedicado (`tabLowCutFilter`) sobe de `20 Hz → 260/320 Hz` na saída da Música A e retorna instantaneamente para `20 Hz` na entrada da Música B, evitando que dois bumbos briguem pelo mesmo espaço.
- **Proteção contra vocal sobre vocal:** Usa `instrumentalness` (ReccoBeats) e medição espectral em tempo real na banda vocal (`300 Hz – 3.4 kHz`) para buscar janelas instrumentais antes de disparar o crossfade e aplicar um dip suave (`-6.5 dB` em `1.4 kHz`) nos médios vocais da faixa saindo.
- **Paginação de playlists + 100 faixas (`v1.44`):** `loadUserPlaylistsDropdown()` segue `data.next` para listar todas as playlists do usuário (até 500), e o carregamento de faixas (Spotify e YouTube) passou de 30 para **100 músicas** por playlist.
- **Set variado de transições Freesound + presença contínua (`v1.46`):** Pool ampliado (`page_size=30`) com histórico anti-repetição (`usedFreesoundIds`) e contador por transição para variar loops, grooves, risers e impactos a cada mistura; os beats e o groove do Freesound agora cobrem **100% da duração da transição (`0s → totalSec`)** sem buracos.
- **Freesound com pegada de pista/DJ (`v1.45`):** Exclui tags indesejadas (`-tag:industrial -tag:weird -tag:alien -tag:ambient -tag:noise -tag:experimental -tag:glitch -tag:horror -tag:cinematic`), ordena por `sort=downloads_desc` (mais baixados pela comunidade) e prioriza queries de pista (`house techno club`, `4x4 kick`, `bassline`, `edm dj riser`, `club bass drop`).
- **Freesound guiado pelas regras de cada transição A → B (`v1.44`):** As queries de loops, grooves, risers e impactos na Freesound API v2 agora variam dinamicamente conforme o plano da transição atual — preset `RISE` vs `FADE`, duração em compassos (3–12s), tom musical derivado da roda Camelot (`camelotToMusicalKey`), nível de energia e proteção contra vocal sobre vocal (com fallback automático para busca genérica).
- ReccoBeats e Sonovault seguem resolvendo **BPM, tom (Camelot), energia e instrumentalidade**.

### Histórico anterior (`v1.33` – `v1.39`)
- **Geração sintética baseada em BPM intermediário:** Calcula `midBpm = Math.round((bpmFrom + bpmTo) / 2)` para gerar **beat**, **groove de baixo** e **hi-hat em loop** na Web Audio API, sem repetir trechos/loops da faixa anterior.
- **Cronograma da transição:**
  - **0s → 15s:** *Fade-out* de **15 segundos** da música anterior.
  - **5s → 20s:** *Fade-in* de **15 segundos** da próxima música, iniciando **5 segundos** após o início do *fade-out* da anterior.
  - **10s → 20s:** **10 segundos** tocando o **cross** (beat, groove e loop no BPM intermediário), iniciando **10 segundos** após o início do *fade-out* da anterior.
- **Master Limiter:** `DynamicsCompressorNode` na saída do DSP para evitar *clipping*/estouro quando múltiplas camadas sonoras se sobrepõem.

---

## 5. Controles Físicos, Scratch e Gravação em Slots (`v1.23` – `v1.35`)
- **Knobs rotativos físicos (`VOL A` e `VOL B`):** Potenciômetros giratórios com arco SVG (`-135°` a `+135°`), suporte a arraste vertical, roda do mouse, teclado e duplo clique para resetar em `100%`.
- **Vinil A e Vinil B:**
  - O **Vinil A** gira conforme o BPM da faixa atual sem *scratch* por *mouse over*.
  - Ao segurar e girar o **Vinil B**, o motor captura o áudio da música atual via *ring buffer* (requer **CAPTURAR ÁUDIO DA ABA** ativo para áudio real da aba) e aplica *scratch* bidirecional com alteração de *pitch* sem derrubar ou pausar o volume da música do Vinil A.
- **Alavanca de 3 posições (`REC + FX`, `REC MUTE`, `REC OFF`):**
  - `REC + FX`: toca o *scratch* com *pitch* no Vinil B e salva o trecho limpo (sem *scratch*) no slot armado.
  - `REC MUTE`: grava o áudio limpo ao vivo ao segurar/arrastar o Vinil B sem emitir som de *scratch*.
  - `REC OFF`: executa o *scratch* sem gravar novos trechos.
- **3 Slots de gravação e reprodução (`REC 1`, `REC 2`, `REC 3`):** Permitem selecionar o slot (`1`, `2`, `3`), gravar automaticamente em sequência e tocar/parar cada trecho capturado (`▶ PLAY` / `⏹ STOP`).
- **Interruptor tipo de luz (`LIMPAR`):** *Rocker switch* posicionado na coluna direita do mixer, logo abaixo do `REC 3`, que acende quando há gravações e limpa os três slots ao ser acionado.

---

## 6. VU Meters e Limpeza de Interface (`v1.21` – `v1.31`)
- **Medição real + sincronia de BPM:** *VU meters* com 16 segmentos por canal, leitura de *RMS* em escala logarítmica com *headroom* (para evitar saturação constante no topo), transiente de graves, *peak hold* e *fallback* sincronizado ao BPM atual quando a captura de aba não está ativa.
- **Rótulo central de vinil com arte do álbum + Display LED 7-segmentos de BPM (`v1.53`–`v1.55`):** O rótulo central fica travado no eixo exato do vinil (girando junto com o disco, sem borda neon) exibindo a capa do álbum cropada redonda (Spotify e YouTube) com pino central. O BPM é renderizado em **display LED 7-segmentos SVG** estilo rádio-relógio espelhado (com segmentos apagados ao fundo e reflexo diagonal no vidro) acompanhado do tom Camelot no canto inferior esquerdo de cada deck.
- **Neve sazonal de Dezembro (`v1.50`):** Ativada automaticamente todo mês de dezembro (`new Date().getMonth() === 11`) e desativada automaticamente nos demais meses. Flocos em `<canvas>` full-screen (`pointer-events: none`) caem e acumulam progressivamente em dunas macias no rodapé da tela e sobre as bordas dos decks, mixer central e botão Play.
- **Layout fluido, proporcional e 100% responsivo (`v1.56`):** Escala tipográfica dinâmica (`clamp(14px, 0.55vw + 8.5px, 19px)`), container amplo (`max-width: 1860px`), pratos e mixer proporcionais à largura da tela, playlist estendida dinamicamente até o rodapé (`flex: 1`) em monitores horizontais, verticais e celulares, e *media queries* completas para tablet/retrato/mobile.
- **Layout enxuto:** Cabeçalho da playlist e botão *Set Demo* removidos; sliders `DIST A`/`DIST B` e `AUTO CROSSFADER` removidos para acomodar os slots de gravação e o interruptor de limpeza.

---

## 7. Pontos de Atenção para Continuidade no Google Antigravity
1. **Captura de áudio da aba (`getDisplayMedia`):** Necessária no navegador para alimentar o *ring buffer* com o áudio real do YouTube/Spotify e habilitar *scratch*/gravação limpa no Vinil B.
2. **YouTube IFrame Player API:** O *host* `#ytPlayerHost` deve permanecer montado/visível na tela para que a reprodução via IFrame não seja bloqueada ou pausada pelo player do YouTube.
3. **Cache de Service Worker (`sw.js`):** Sempre incrementar `CACHE_NAME` (atualmente `xbeat-v1.56`, com estratégia *network-first*) ao publicar novas versões para evitar que clientes antigos sirvam `index.html` desatualizado.