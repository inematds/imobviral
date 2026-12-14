# Falhas

| data | o que quebrou | menor correção | prompt \| infra |
|---|---|---|---|
| 12/12/2026 | número com unidade longa ("+1.500 imóveis") saía cortado na direita e a marca comprida passava da margem | `palco.html`: o número encolhe até caber; espaçamento da marca em `em`, para escalar junto | infra |
| 13/12/2026 | o banner mostra `inematds.github.io/imobviral`, mas a raiz dava 404 (o guia fica em `/guia/`) | `index.html` na raiz só com redirecionamento para `guia/` | infra |
| 14/12/2026 | rodada de teste (`VALIDAR=1`) no sábado ou domingo publicaria o vídeo longo no YouTube: só o curto recebia o `SEM_YT` (achado na revisão do playbook, nada saiu) | `auto/rodar.sh`: `VALIDAR` passa `SEM_YT=1` também ao `longo.sh` | infra |
