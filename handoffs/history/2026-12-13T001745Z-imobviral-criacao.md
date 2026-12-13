# Handoff — 2026-12-12 — imobviral aprovado, timers das 07:00 ligados; falta publicar o projeto

## Projeto e escopo
`~/projetos/imobviral`, clone do advviral para corretores e donos de imobiliária. Pedido do Nei: criar o projeto, validar as fontes, vídeo no v3, depois publicar no portal e no INEMA.VIBE e colocar no lives1. Também tocado: `~/projetos/radar-viral`.

## Objetivo atual
Publicar o projeto: repo GitHub, guia PT/EN/ES, portal e INEMA.VIBE. Pronto = push nos repos, guia respondendo 200 e tópico no INEMA.VIBE.

## Estado aceito
- [confirmed] Vídeo de validação enviado ao v3 (msg 3461) e aprovado pelo Nei ("ok aprovado") — evidência: arquivo: CLAUDE.md
- [confirmed] 10 fontes aprovadas — evidência: arquivo: canais.json
- [confirmed] Timers imobviral-diario/semanal/domingo ligados, 07:00 — evidência: commit 5304b07 | teste: systemctl --user list-timers → próximo 13/12 07:00
- [confirmed] Nicho no Radar Viral com fila_x3 lives1 — evidência: commit d6e621a do radar-viral (repo sem remoto)
- [confirmed] Número cortado e marca fora da margem corrigidos no palco — evidência: commit e88360f

## Proposto / tentado, não confirmado
- [unverified] Entrega real ao lives1: a primeira é a rodada de domingo, 13/12 às 07:00
- [unverified] Longo 16:9 do imobviral nunca foi renderizado

## Decisões
- O vídeo de validação não foi ao YouTube: a edição de domingo cobre quase a mesma semana e repetiria assuntos
- Horário de publicação é do x3 (07, 10, 12, 16, 20 h no lives1); 07:00 é o início da geração

## Não fazer (restrições e travas)
- Nenhuma API de modelo; tradução só pelo inema-traduz — fonte: ~/.claude/CLAUDE.md
- Não aceitar troca de plano do HeyGen; não editar .sh com rodada em execução — fonte: CLAUDE.md
- Não mexer no Vercel; não remover nada no Telegram sem aprovação individual — fonte: ~/.claude/CLAUDE.md
- Não repetir o comando em lote negado pelo Nei nesta sessão (ensaio do radar com rm -rf); foi refeito em passos menores — fonte: só nesta conversa

## Arquivos alterados
- `canais.json`, `pesquisa/influenciadores.md`, `README.md`, `CLAUDE.md` — aprovação e agenda
- `motor/palco.html`, `FALHAS.md` — correção de layout
- Fora do projeto: `~/projetos/radar-viral/radar.json` e README; `~/.config/systemd/user/imobviral-*`

## Memória e regras duráveis tocadas
- nenhuma

## Verificação
- Rodado: `radar.py estado` → imobviral listado com fila_x3 lives1
- Rodado: ffprobe/ebur128 no vídeo → 116,9 s, -14,0 LUFS
- Não rodado: entrega do imobviral ao x3 — só acontece com a primeira edição real

## Estado em execução
- Processos em segundo plano: nenhum (só os timers)
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum

## Perguntas abertas e adiados
- Adiado: PLAYBOOK.md

## Pela metade
- Publicação do projeto — parou em: guia ainda não escrito — falta: repo inematds/imobviral, capa, banners, guia PT/EN/ES, READMEs en/es, portal, INEMA.VIBE, linha em ~/projetos/wifi/projetos.md

## Próxima ação exata
Gerar guia pelo modelo ~/projetos/confere-link/guia e publicar; o Nei já aprovou depois de ler essa lista.

## Mapa de retomada
- `CLAUDE.md`
- `README.md`
- `pesquisa/influenciadores.md`

## Perguntas-teste
1. Qual é a tarefa atual e o critério de pronto? → publicar o projeto (guia, portal, VIBE) — fonte: só nesta conversa — chave: `portal`
2. Qual foi a última decisão e por quê? → timer às 07:00 no lives1, pedido do Nei — fonte: CLAUDE.md — chave: `lives1`
3. O que não pode mudar? → roteiro só com fato da transcrição — fonte: README.md — chave: `transcrição`
4. O que está pela metade? → guia e publicação — fonte: só nesta conversa — chave: `guia`
5. Qual é a próxima ação, por quê, e ela precisa de aprovação? → gerar o guia; já aprovado — fonte: só nesta conversa — chave: `guia`

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 5304b075c8710bff2737f2f8b14cc430e18840bf · branch: main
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
- `canais.json` · sha256:40a2c6e803b6 · citado
- `pesquisa/influenciadores.md` · sha256:91a345d1565a · citado
- `README.md` · sha256:b9ac013dc2ca · citado
- `CLAUDE.md` · sha256:df8cd75d5773 · citado
- `motor/palco.html` · sha256:dd9bae272ffc · citado
- `FALHAS.md` · sha256:5f165df9c15d · citado

### Repo do trabalho: /home/nmaldaner/projetos/radar-viral
- commit: d6e621a889df338d1ae4255af6054cd2d4bef50d · branch: main
- arquivos sujos: 0
- impressão de todos os sujos: e3b0c44298fc1c14
<!-- handoff-estado:fim -->
