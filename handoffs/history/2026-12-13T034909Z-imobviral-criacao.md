# Handoff — 2026-12-13 — imobviral publicado; faltam PLAYBOOK e vídeo do guia

## Projeto e escopo
`~/projetos/imobviral`, pedido do Nei: projeto novo, timer das 07:00 no lives1, portal e INEMA.VIBE.

## Objetivo atual
Publicação concluída. Resta completar as três visões (PLAYBOOK.md) e o vídeo explicativo do guia.

## Estado aceito
- [confirmed] Repo público e guia PT/EN/ES no ar — evidência: teste: curl nas 3 URLs do guia → 200
- [confirmed] Portal, busca e PRO enviados — evidência: portal 308ba09, inemabuscas 86fafad, inemapro-mono 6561736
- [confirmed] Tópico no INEMA.VIBE https://t.me/c/3650752323/4637, MENU e INEMA.VIP 306 — evidência: log postagens.jsonl do telegramtopicosindex
- [confirmed] Raiz do site redireciona para o guia — evidência: arquivo: index.html

## Proposto / tentado, não confirmado
- [unverified] Primeira rodada automática: domingo 13/12 às 07:00, com a versão longa estreando

## Decisões
- Vídeo de validação fora do YouTube: a edição de domingo cobre quase a mesma semana

## Não fazer (restrições e travas)
- Não mexer no Vercel; não remover nada no Telegram sem aprovação individual — fonte: ~/.claude/CLAUDE.md
- Nenhuma API de modelo; não aceitar troca de plano do HeyGen — fonte: ~/.claude/CLAUDE.md

## Arquivos alterados
- `index.html`, `FALHAS.md`

## Memória e regras duráveis tocadas
- nenhuma

## Verificação
- Rodado: npm test do portal → 12 passam, 1 falha por cinco títulos antigos acima de 90 caracteres, nenhum do imobviral
- Não rodado: a versão longa do fim de semana

## Estado em execução
- Processos em segundo plano: nenhum (só os timers imobviral-*)
- Servidores / portas: nenhum
- Worktrees / branches abertos: `backup-antes-publicar` só local (não enviar)

## Perguntas abertas e adiados
- Aberta: o Nei quer o PLAYBOOK e o vídeo explicativo agora?
- Adiado: checar.py comparar os números da tela

## Pela metade
- nada

## Próxima ação exata
Depois das 07:00 de 13/12, conferir `journalctl --user -u imobviral-domingo`. PLAYBOOK e vídeo só com o ok do Nei.

## Mapa de retomada
- `CLAUDE.md`
- `README.md`
- `guia/index.html`

## Perguntas-teste
1. Qual é a tarefa atual e o critério de pronto? → PLAYBOOK e vídeo do guia — fonte: só nesta conversa — chave: `PLAYBOOK`
2. Qual foi a última decisão e por quê? → vídeo de validação fora do YouTube — fonte: só nesta conversa — chave: `validação`
3. O que não pode mudar? → só fato da transcrição no vídeo — fonte: README.md — chave: `transcrição`
4. O que está pela metade? → nada — fonte: só nesta conversa — chave: `nada`
5. Qual é a próxima ação, por quê, e ela precisa de aprovação? → conferir a rodada das 07:00 — fonte: só nesta conversa — chave: `07:00`

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 63ad0367a03de1c1b5d46a8c26a789af9f8c156d · branch: main
- arquivos sujos fora de handoffs/: 12
- `edicoes/2026-12-12-semanal-validacao/avatar/fala-b1.txt` · sha256:90b97fc869ac · sujo
- `edicoes/2026-12-12-semanal-validacao/avatar/fala.txt` · sha256:90b97fc869ac · sujo
- `edicoes/2026-12-12-semanal-validacao/avatar/tempos.json` · sha256:a216776c81c6 · sujo
- `edicoes/2026-12-12-semanal-validacao/avatar/video_id-b1.txt` · sha256:e5e15b25f2b5 · sujo
- `edicoes/2026-12-12-semanal-validacao/avatar/video_id.txt` · sha256:e5e15b25f2b5 · sujo
- `edicoes/2026-12-12-semanal-validacao/base.md` · sha256:a088eb20799c · sujo
- `edicoes/2026-12-12-semanal-validacao/legenda.txt` · sha256:c6f9e5506460 · sujo
- `edicoes/2026-12-12-semanal-validacao/respiros.json` · sha256:16c094724a83 · sujo
- `edicoes/2026-12-12-semanal-validacao/roteiro.json` · sha256:f920b656a7f9 · sujo
- `edicoes/2026-12-12-semanal-validacao/transcritos.txt` · sha256:1139460e6e12 · sujo
- `edicoes/2026-12-12-semanal-validacao/usados-ids.txt` · sha256:01ba4719c80b · sujo
- `edicoes/2026-12-12-semanal-validacao/videos.tsv` · sha256:d0856004c41d · sujo
- `index.html` · sha256:1370376b5ed9 · citado
- `FALHAS.md` · sha256:aec126db99ed · citado
- `CLAUDE.md` · sha256:df8cd75d5773 · citado
- `README.md` · sha256:deb045b6b2c1 · citado
- `guia/index.html` · sha256:0481a8a283b1 · citado
<!-- handoff-estado:fim -->
