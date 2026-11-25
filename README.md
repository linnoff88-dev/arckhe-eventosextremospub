# eventosextremospub

[![Eventos Extremos](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O eventosextremospub êÂ© um conjunto de scripts que transforma um alerta de tempo severo num vêÂ­deo curto vertical (Reels, Shorts, TikTok). Ele baixa os dados de fontes pêÂºblicas: alertas do INMET com a lista de municêÂ­pios, imagens do satêÂ©lite GOES-19 pela NASA e previsêÂ£o de chuva e vento do Open-Meteo. Depois anima tudo num mapa 3D do Sul do Brasil, com narraêÂ§êÂ£o e legenda palavra a palavra. êâ° para quem produz conteêÂºdo sobre clima e quer nêÂºmeros conferidos, com a fonte na tela, em vez de repostar print de site. Precisa de um computador com placa de vêÂ­deo, Node com Playwright, Python, ffmpeg e, para a voz, o projeto cardshorts.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## Detalhes

VêÂ­deos curtos 9:16 sobre **eventos extremos do clima** no estilo "sala de crise": mapa animado com dados reais (alertas por municêÂ­pio, satêÂ©lite, vento, chuva prevista), cada nêÂºmero aparecendo no instante em que êÂ© dito, narraêÂ§êÂ£o com a voz do Nei e avatar.

O projeto tem trêÂªs partes:

1. **NotêÂ­cias de fonte segura** (`coleta/`, `fontes-clima.md`): INMET (avisos por municêÂ­pio), NASA GIBS / NOAA GOES-19 (satêÂ©lite), Open-Meteo (previsêÂ£o em grade), MetSul, Defesa Civil. Cada nêÂºmero leva fonte e horêÂ¡rio, e o que jêÂ¡ aconteceu fica separado da previsêÂ£o.
2. **AnimaêÂ§êÂ£o que prende** (`motor/`): deck.gl no Chrome sem janela, quadro a quadro, pela GPU (Vulkan, ~0,1 s por quadro). Recursos:
   - municêÂ­pios coloridos pelo nêÂ­vel do alerta;
   - colunas 3D;
   - timelapse do infravermelho das tempestades;
   - partêÂ­culas de vento;
   - rios desenhados aos poucos;
   - pinos de cidade;
   - contadores e legenda palavra a palavra.
3. **Avatar**: Nei pelo estêÂºdio do HeyGen (sem API de geraêÂ§êÂ£o), no formato 9:16 do explicavideos. `avatar/retempo.py` alinha o mapa êÂ  fala do avatar e `motor/compor_avatar.sh` monta.

## Regras de cada vêÂ­deo

- O quadro 0 jêÂ¡ vem cheio: data **dd/mm/aaaa** e a manchete viral com o nêÂºmero mais forte que tenha fonte (ex.: "ATêâ° 300 MM").
- SêÂ³ nêÂºmeros com fonte, e a fonte aparece na tela.
- A fala êÂ© no tom do Nei: direta, tratando por "vocêÂª", pergunta ao espectador ("pra onde vocêÂª vai?"), preparaêÂ§êÂ£o prêÂ¡tica e o fecho sêÂ³ no ARCKHê AI (sem "segue o canal").

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  = sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â = script/timer êÂ· ê°Å¸Â¤â = `claude -p` (assinatura)

Rodadas automêÂ¡ticas (`auto/rodar.sh <dia> <modo>`, timers em `auto/systemd`): Clima 24 h 05:30 êÂ· PrevisêÂ£o do Dia 10:00 êÂ· Clima do DIA 12:30 êÂ· Alerta da semana (prêÂ³ximos 7 dias a partir de amanhêÂ£) segê¢â¬âsêÂ¡b 14:00 êÂ· Clima no Mundo 18:00 êÂ· Impacto Sul 21:00 (vêÂ­deos do dia do TikTok @temponosul) êÂ· Alerta da semana + 15 dias domingo 14:00. Todas publicam no lives10 + Instagram/TikTok eventos.extremos (metritds), sêÂ³ com avatar.

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Timer dispara | `systemctl --user list-timers` ê¢â â `auto/rodar.sh <dia> <modo>` (uma rodada por vez, trava `auto/.rodando`; datas em `auto/pular.txt` sêÂ£o puladas) | ê¢Å¡â¢ê¯Â¸Â |
| 2 | Fonte | Impacto Sul: `auto/fonte-sul.sh` (vêÂ­deos do dia do TikTok @temponosul listados por `auto/tiktok_lista.mjs`, ARCKHêvox baixa e transcreve); PrevisêÂ£o: `auto/fonte-previsao.sh` (êÂºltimo vêÂ­deo de previsêÂ£o, legenda do YT ê¢â â Groq ê¢â â Whisper); Dia: `auto/boletim.sh`; demais: `coleta/ultimas24h.py` + satêÂ©lite GIBS | ê¢Å¡â¢ê¯Â¸Â |
| 3 | Roteiro + cena + versêÂ£o mapa | `claude -p` com `auto/roteiro-<modo>.md` ê¢â â `falas.json`, `gerar_cena.py`, `video.mp4`, `yt.txt`. PrevisêÂ£o e semana seguem "CHAMADA E TOM FORTES" (gancho = 1 fato, 1 lugar, 1 nêÂºmero, quando). Login vencido ê¢â â nova tentativa em 5 min | ê°Å¸Â¤â |
| 4 | PortêÂµes | tom "vocêÂª", sem "tu"/alêÂ­vio/"segue o canal", sem a palavra morte, < 3 min | ê¢Å¡â¢ê¯Â¸Â |
| 5 | Avatar | `auto/avatar.sh` (estêÂºdio HeyGen, assinatura) ê¢â â `video-avatar.mp4`; falhou ê¢â â versêÂ£o mapa | ê¢Å¡â¢ê¯Â¸Â |
| 6 | YouTube | `yt-pubx publicar --canal lives10` (Short, têÂ­tulo do `yt.txt` + #Shorts) | ê¢Å¡â¢ê¯Â¸Â |
| 7 | Bot v3 | vêÂ­deo + link + pontos do `yt.txt` | ê¢Å¡â¢ê¯Â¸Â |
| 8 | Instagram + TikTok | sêÂ³ o vêÂ­deo COM avatar (Nei, 05/11/2026), `auto/metritds.sh <ediêÂ§êÂ£o> <vêÂ­deo>` ê¢â â release `social` deste repo ê¢â â `claude -p` agenda no Instagram eventos.extremos (Reel atêÂ© 180 s) e no TikTok eventos.extremos, marca eventosextremos (metritds; nunca no ARCKHê.tds) em agora + 10 min ê¢â â faixa azul no v3. `SEM_TIKTOK=1` pula | ê¢Å¡â¢ê¯Â¸Âê°Å¸Â¤â |
| 9 | git | arquivos leves da ediêÂ§êÂ£o, autor linnoff88-dev, push | ê¢Å¡â¢ê¯Â¸Â |
| 10 | Limpeza | `auto/limpa-videos.sh --aplicar` todo dia êÂ s 04:40 (timer `limpa-videos`): apaga os `.mp4` das ediêÂ§êÂµes com mais de 10 dias (Nei, 09/11/2026); roteiro, dados e o que o git rastreia ficam. Sem `--aplicar` sêÂ³ mostra | ê¢Å¡â¢ê¯Â¸Â |

Desde 09/11/2026 os passos pesados (Whisper local das fontes, voz local, retempo, render do mapa e do avatar, prêÂ©via) passam pela vaga da mêÂ¡quina (`motor/vaga.sh` ê¢â â `~/projetos/wifi/scripts/fila-vaga`, no lugar do `.render.lock` quando a fila existe; saêÂ­da 75 = mêÂ¡quina ocupada, avisa e sai) e cada rodada grava inêÂ­cio e fim no placar (`~/projetos/wifi/scripts/rodada hoje`).

## Uso (uma ediêÂ§êÂ£o)

```bash
geo/baixar.sh && python3 motor/prep_geo.py                       # base geogrêÂ¡fica (1 vez)
E=edicoes/2026-10-09-alerta-sul
python3 coleta/inmet_avisos.py $E                                 # alertas por municêÂ­pio
python3 coleta/satelite_gibs.py $E --base 2026-10-08T18:00 --de 2026-10-08T12:00 --ate 2026-10-09T05:00
python3 coleta/openmeteo.py $E --dia 2026-10-09                   # chuva 7 dias + vento
# escreva $E/falas.json (as falas) e $E/base.md (a pesquisa)
python3 $E/narrar.py                                              # voz do Nei, conferida por transcriêÂ§êÂ£o
python3 $E/gerar_cena.py                                          # linha do tempo ê¢â â cena.js
node motor/render.mjs $E --quadros 0,10,30                        # prêÂ©via de quadros
motor/montar.sh $E $E/video.mp4                                   # vêÂ­deo final
```

Outra regiêÂ£o: `python3 motor/prep_geo.py --regiao nne` gera `motor/geo-nne.js` (Norte + Nordeste) e `--regiao br` gera `motor/geo-br.js` (PacêÂ­fico + Brasil, sêÂ³ estados, pintados por `estados` na cena); qualquer camada do GIBS sai com `coleta/gibs_camada.py`; a coleta usa `inmet_avisos.py --ufs ... --nome alertas_nne.json`, `satelite_gibs.py --bbox ...` (sem `--de/--ate` baixa sêÂ³ a base) e `openmeteo_calor.py` (mêÂ¡xima, umidade e chuva); o render recebe `GEO=geo-nne.js`.

A voz usa o motor do [cardshorts](https://github.com/linnoff88-dev/cardshorts) (Chatterbox + Whisper locais).

## EdiêÂ§êÂµes

| Data | EdiêÂ§êÂ£o | O que mostra |
|---|---|---|
| 09/10/2026 | `edicoes/2026-10-09-alerta-sul` (com e sem avatar; YouTube lives10) | 529 cidades em vermelho (INMET), rajada de 109 km/h, 113 mm em SêÂ£o Borja, mapa do fim de semana, atêÂ© 204 mm em 7 dias (Open-Meteo) |
| 09/10/2026 | `edicoes/2026-10-09-alerta-norte-nordeste` (voz dinêÂ¢mica; `GEO=geo-nne.js`) | 1.210 cidades em alerta de ar seco (474 em laranja, atêÂ© 12%), atêÂ© 41,7 êÂ°C no PI (Open-Meteo), 1.731 focos num dia (INPE), Rio Negro ê¢Ëâ5,21 m, tempestade em AC/RO/AM, pico atêÂ© dezembro (El NiêÂ±o), gatilho de comentêÂ¡rio |
| 09/10/2026 | `edicoes/2026-10-09-el-nino` (explicativo para leigos; `GEO=geo-br.js`, sêÂ³ estados; mar quente da NASA) | El NiêÂ±o "nêÂ£o êÂ© piada": 83% de chance de ser o mais forte desde 1950 (NOAA), mar perto do Peru +5,3 êÂ°C, seca no Norte/Nordeste e chuva no Sul (Painel El NiêÂ±o nêÂº 4), pico atêÂ© dezembro, o que fazer (CEP por mensagem para 40199) | NOAA/CPC, NASA GIBS (GHRSST MUR), Painel El NiêÂ±o (INMET, INPE, ANA, Cemaden, SGB, Sedec, Censipam) |

LicenêÂ§a MIT. Dados de terceiros seguem as licenêÂ§as das fontes (INMET, NASA/NOAA, Open-Meteo, IBGE, Natural Earth).

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe