# eventosextremospub

[![Eventos Extremos](guia/assets/banner.jpg)](https://inematds.github.io/eventosextremospub/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O eventosextremospub Ã© um conjunto de scripts que transforma um alerta de tempo severo num vÃ­deo curto vertical (Reels, Shorts, TikTok). Ele baixa os dados de fontes pÃºblicas: alertas do INMET com a lista de municÃ­pios, imagens do satÃ©lite GOES-19 pela NASA e previsÃ£o de chuva e vento do Open-Meteo. Depois anima tudo num mapa 3D do Sul do Brasil, com narraÃ§Ã£o e legenda palavra a palavra. Ã‰ para quem produz conteÃºdo sobre clima e quer nÃºmeros conferidos, com a fonte na tela, em vez de repostar print de site. Precisa de um computador com placa de vÃ­deo, Node com Playwright, Python, ffmpeg e, para a voz, o projeto cardshorts.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/eventosextremospub/guia/**

## Detalhes

VÃ­deos curtos 9:16 sobre **eventos extremos do clima** no estilo "sala de crise": mapa animado com dados reais (alertas por municÃ­pio, satÃ©lite, vento, chuva prevista), cada nÃºmero aparecendo no instante em que Ã© dito, narraÃ§Ã£o com a voz do Nei e avatar.

O projeto tem trÃªs partes:

1. **NotÃ­cias de fonte segura** (`coleta/`, `fontes-clima.md`): INMET (avisos por municÃ­pio), NASA GIBS / NOAA GOES-19 (satÃ©lite), Open-Meteo (previsÃ£o em grade), MetSul, Defesa Civil. Cada nÃºmero leva fonte e horÃ¡rio, e o que jÃ¡ aconteceu fica separado da previsÃ£o.
2. **AnimaÃ§Ã£o que prende** (`motor/`): deck.gl no Chrome sem janela, quadro a quadro, pela GPU (Vulkan, ~0,1 s por quadro). Recursos:
   - municÃ­pios coloridos pelo nÃ­vel do alerta;
   - colunas 3D;
   - timelapse do infravermelho das tempestades;
   - partÃ­culas de vento;
   - rios desenhados aos poucos;
   - pinos de cidade;
   - contadores e legenda palavra a palavra.
3. **Avatar**: Nei pelo estÃºdio do HeyGen (sem API de geraÃ§Ã£o), no formato 9:16 do explicavideos. `avatar/retempo.py` alinha o mapa Ã  fala do avatar e `motor/compor_avatar.sh` monta.

## Regras de cada vÃ­deo

- O quadro 0 jÃ¡ vem cheio: data **dd/mm/aaaa** e a manchete viral com o nÃºmero mais forte que tenha fonte (ex.: "ATÃ‰ 300 MM").
- SÃ³ nÃºmeros com fonte, e a fonte aparece na tela.
- A fala Ã© no tom do Nei: direta, tratando por "vocÃª", pergunta ao espectador ("pra onde vocÃª vai?"), preparaÃ§Ã£o prÃ¡tica e o fecho sÃ³ no inema.club (sem "segue o canal").

## O processo, do inÃ­cio ao fim

ðŸ§  = sessÃ£o com o Nei Â· âš™ï¸ = script/timer Â· ðŸ¤– = `claude -p` (assinatura)

Rodadas automÃ¡ticas (`auto/rodar.sh <dia> <modo>`, timers em `auto/systemd`): Clima 24 h 05:30 Â· PrevisÃ£o do Dia 10:00 Â· Clima do DIA 12:30 Â· Alerta da semana (prÃ³ximos 7 dias a partir de amanhÃ£) segâ€“sÃ¡b 14:00 Â· Clima no Mundo 18:00 Â· Impacto Sul 21:00 (vÃ­deos do dia do TikTok @temponosul) Â· Alerta da semana + 15 dias domingo 14:00. Todas publicam no lives10 + Instagram/TikTok eventos.extremos (metritds), sÃ³ com avatar.

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Timer dispara | `systemctl --user list-timers` â†’ `auto/rodar.sh <dia> <modo>` (uma rodada por vez, trava `auto/.rodando`; datas em `auto/pular.txt` sÃ£o puladas) | âš™ï¸ |
| 2 | Fonte | Impacto Sul: `auto/fonte-sul.sh` (vÃ­deos do dia do TikTok @temponosul listados por `auto/tiktok_lista.mjs`, inemavox baixa e transcreve); PrevisÃ£o: `auto/fonte-previsao.sh` (Ãºltimo vÃ­deo de previsÃ£o, legenda do YT â†’ Groq â†’ Whisper); Dia: `auto/boletim.sh`; demais: `coleta/ultimas24h.py` + satÃ©lite GIBS | âš™ï¸ |
| 3 | Roteiro + cena + versÃ£o mapa | `claude -p` com `auto/roteiro-<modo>.md` â†’ `falas.json`, `gerar_cena.py`, `video.mp4`, `yt.txt`. PrevisÃ£o e semana seguem "CHAMADA E TOM FORTES" (gancho = 1 fato, 1 lugar, 1 nÃºmero, quando). Login vencido â†’ nova tentativa em 5 min | ðŸ¤– |
| 4 | PortÃµes | tom "vocÃª", sem "tu"/alÃ­vio/"segue o canal", sem a palavra morte, < 3 min | âš™ï¸ |
| 5 | Avatar | `auto/avatar.sh` (estÃºdio HeyGen, assinatura) â†’ `video-avatar.mp4`; falhou â†’ versÃ£o mapa | âš™ï¸ |
| 6 | YouTube | `yt-pubx publicar --canal lives10` (Short, tÃ­tulo do `yt.txt` + #Shorts) | âš™ï¸ |
| 7 | Bot v3 | vÃ­deo + link + pontos do `yt.txt` | âš™ï¸ |
| 8 | Instagram + TikTok | sÃ³ o vÃ­deo COM avatar (Nei, 05/11/2026), `auto/metritds.sh <ediÃ§Ã£o> <vÃ­deo>` â†’ release `social` deste repo â†’ `claude -p` agenda no Instagram eventos.extremos (Reel atÃ© 180 s) e no TikTok eventos.extremos, marca eventosextremos (metritds; nunca no inema.tds) em agora + 10 min â†’ faixa azul no v3. `SEM_TIKTOK=1` pula | âš™ï¸ðŸ¤– |
| 9 | git | arquivos leves da ediÃ§Ã£o, autor inematds, push | âš™ï¸ |
| 10 | Limpeza | `auto/limpa-videos.sh --aplicar` todo dia Ã s 04:40 (timer `limpa-videos`): apaga os `.mp4` das ediÃ§Ãµes com mais de 10 dias (Nei, 09/11/2026); roteiro, dados e o que o git rastreia ficam. Sem `--aplicar` sÃ³ mostra | âš™ï¸ |

Desde 09/11/2026 os passos pesados (Whisper local das fontes, voz local, retempo, render do mapa e do avatar, prÃ©via) passam pela vaga da mÃ¡quina (`motor/vaga.sh` â†’ `~/projetos/wifi/scripts/fila-vaga`, no lugar do `.render.lock` quando a fila existe; saÃ­da 75 = mÃ¡quina ocupada, avisa e sai) e cada rodada grava inÃ­cio e fim no placar (`~/projetos/wifi/scripts/rodada hoje`).

## Uso (uma ediÃ§Ã£o)

```bash
geo/baixar.sh && python3 motor/prep_geo.py                       # base geogrÃ¡fica (1 vez)
E=edicoes/2026-10-09-alerta-sul
python3 coleta/inmet_avisos.py $E                                 # alertas por municÃ­pio
python3 coleta/satelite_gibs.py $E --base 2026-10-08T18:00 --de 2026-10-08T12:00 --ate 2026-10-09T05:00
python3 coleta/openmeteo.py $E --dia 2026-10-09                   # chuva 7 dias + vento
# escreva $E/falas.json (as falas) e $E/base.md (a pesquisa)
python3 $E/narrar.py                                              # voz do Nei, conferida por transcriÃ§Ã£o
python3 $E/gerar_cena.py                                          # linha do tempo â†’ cena.js
node motor/render.mjs $E --quadros 0,10,30                        # prÃ©via de quadros
motor/montar.sh $E $E/video.mp4                                   # vÃ­deo final
```

Outra regiÃ£o: `python3 motor/prep_geo.py --regiao nne` gera `motor/geo-nne.js` (Norte + Nordeste) e `--regiao br` gera `motor/geo-br.js` (PacÃ­fico + Brasil, sÃ³ estados, pintados por `estados` na cena); qualquer camada do GIBS sai com `coleta/gibs_camada.py`; a coleta usa `inmet_avisos.py --ufs ... --nome alertas_nne.json`, `satelite_gibs.py --bbox ...` (sem `--de/--ate` baixa sÃ³ a base) e `openmeteo_calor.py` (mÃ¡xima, umidade e chuva); o render recebe `GEO=geo-nne.js`.

A voz usa o motor do [cardshorts](https://github.com/inematds/cardshorts) (Chatterbox + Whisper locais).

## EdiÃ§Ãµes

| Data | EdiÃ§Ã£o | O que mostra |
|---|---|---|
| 09/10/2026 | `edicoes/2026-10-09-alerta-sul` (com e sem avatar; YouTube lives10) | 529 cidades em vermelho (INMET), rajada de 109 km/h, 113 mm em SÃ£o Borja, mapa do fim de semana, atÃ© 204 mm em 7 dias (Open-Meteo) |
| 09/10/2026 | `edicoes/2026-10-09-alerta-norte-nordeste` (voz dinÃ¢mica; `GEO=geo-nne.js`) | 1.210 cidades em alerta de ar seco (474 em laranja, atÃ© 12%), atÃ© 41,7 Â°C no PI (Open-Meteo), 1.731 focos num dia (INPE), Rio Negro âˆ’5,21 m, tempestade em AC/RO/AM, pico atÃ© dezembro (El NiÃ±o), gatilho de comentÃ¡rio |
| 09/10/2026 | `edicoes/2026-10-09-el-nino` (explicativo para leigos; `GEO=geo-br.js`, sÃ³ estados; mar quente da NASA) | El NiÃ±o "nÃ£o Ã© piada": 83% de chance de ser o mais forte desde 1950 (NOAA), mar perto do Peru +5,3 Â°C, seca no Norte/Nordeste e chuva no Sul (Painel El NiÃ±o nÂº 4), pico atÃ© dezembro, o que fazer (CEP por mensagem para 40199) | NOAA/CPC, NASA GIBS (GHRSST MUR), Painel El NiÃ±o (INMET, INPE, ANA, Cemaden, SGB, Sedec, Censipam) |

LicenÃ§a MIT. Dados de terceiros seguem as licenÃ§as das fontes (INMET, NASA/NOAA, Open-Meteo, IBGE, Natural Earth).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe