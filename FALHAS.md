# Falhas

| data | o que quebrou | menor correção | prompt \| infra |
|---|---|---|---|
| 29/12/2026 | Áudio dos vídeos do YouTube deixou de baixar ("Requested format is not available"): os scripts usavam o Python do sistema, com yt-dlp de agosto, que falha no player atual | download pelo `venv/bin/python` do inemavox (yt-dlp de dezembro) em `coleta/transcrever.sh`; testado com vídeo que falhava | infra |
| 16/12/2026 | o diário de segunda (14/12) repetiu 3 dos 5 vídeos do domingo, com o mesmo assunto no título: `usados.py ids` só contava vídeos de outro diário | `ids` e `recentes` contam todo vídeo publicado, de qualquer modo | prompt |
| 12/12/2026 | número com unidade longa ("+1.500 imóveis") saía cortado na direita e a marca comprida passava da margem | `palco.html`: o número encolhe até caber; espaçamento da marca em `em`, para escalar junto | infra |
| 13/12/2026 | o banner mostra `inematds.github.io/imobviral`, mas a raiz dava 404 (o guia fica em `/guia/`) | `index.html` na raiz só com redirecionamento para `guia/` | infra |
| 14/12/2026 | rodada de teste (`VALIDAR=1`) no sábado ou domingo publicaria o vídeo longo no YouTube: só o curto recebia o `SEM_YT` (achado na revisão do playbook, nada saiu) | `auto/rodar.sh`: `VALIDAR` passa `SEM_YT=1` também ao `longo.sh` | infra |
