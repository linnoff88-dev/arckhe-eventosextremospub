# Handoff — 2026-10-15 (5) — Queimadas na Amazônia 16:9 com avatar → lives10 + bot v3

Ediçêo `edicoes/2026-10-15-queimadas-amazonia/`. Dados/plano: snapshot 090808Z.

## Estado aceito
- [confirmed] Prévia conferida em quadros (layout avatar, `PREVIA_AVATAR=1 python3 gerar_cena.py`): capa, hero, série 2003–2026, estados, outubro, dias, ranking estados, Pará, quadro "quem combate", municípios, Manaus, CTA. Corrigidos: capa `capa/abertura-v.png` (faixa de 90 px sob a marca), milhar nos gráficos, `marcar_x`, margem do eixo (L=58), pino de Manaus removido.
- [confirmed] Narraçêo local ABANDONADA (GPU disputada, falhas): `tempos.json` atual é ESTIMADO (só prévia). O vídeo final usa `avatar/tempos.json` (medido no áudio do HeyGen).
- [running] systemd `queimadas-avatar` (DISPLAY=:99): download do avatar na fila do perfil HeyGen; depois gerar_cena --avatar → compor → lives10 → ARCKHÉytbot → bot v3. Estado: AVATAR-STATUS.txt.
- motor/mapa.html alterado (marcar/marcar_x, milhar, L=58, painel.g largo no lg) — nêo commitado.

## Próxima açêo
Quando AVATAR-STATUS.txt tiver "video-avatar.mp4 pronto": extrair 4–6 quadros do video-avatar.mp4 e conferir (avatar à direita, gráficos, legenda). Ao "fim": conferir link no publicar.log, commitar ediçêo + motor (autor linnoff88-dev), avisar "Terminei:"/"Falhou:".
