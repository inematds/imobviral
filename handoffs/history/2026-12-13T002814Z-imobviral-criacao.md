# Handoff — 2026-12-12 — imobviral: timers ligados, guia PT em conferência, falta publicar

## Projeto e escopo
`~/projetos/imobviral`. Pedido do Nei: projeto novo, fontes validadas, vídeo no v3, timer das 07:00 no lives1, portal e INEMA.VIBE. Também tocado: `~/projetos/radar-viral`.

## Objetivo atual
Publicar repo, guia PT/EN/ES, portal e INEMA.VIBE. Pronto = push nos repos, 3 URLs do guia em 200 e tópico criado.

## Estado aceito
- [confirmed] Vídeo e fontes aprovados pelo Nei; timers das 07:00 ligados — evidência: commit 5304b07
- [confirmed] 6º radar registrado, fila_x3 lives1 — evidência: commit d6e621a do radar-viral
- [confirmed] Guia PT, README PT, capa, 6 banners, fotos e workflow do Pages prontos — evidência: arquivo: guia/index.html
- [confirmed] Revisor reprovou (7) e as correções entraram — evidência: arquivo: README.md

## Proposto / tentado, não confirmado
- [unverified] Conferência do revisor em andamento
- [unverified] Primeira entrega real ao lives1: 13/12 às 07:00

## Decisões
- Vídeo de validação não foi ao YouTube: a edição de domingo cobre quase a mesma semana
- Botão principal do guia é assistir; montar é secundário
- Post do VIBE usa `guia/assets/banner.jpg` como capa (a capa gerada dizia só "Imóveis em 3 minutos")

## Não fazer (restrições e travas)
- Nenhuma API de modelo; tradução só pelo inema-traduz — fonte: ~/.claude/CLAUDE.md
- Não mexer no Vercel; não remover nada no Telegram sem aprovação individual — fonte: ~/.claude/CLAUDE.md
- Não usar a sessão do Telegram entre 23:20 e 23:55 — fonte: ~/.claude/skills/postar-telegram/SKILL.md
- Não aceitar troca de plano do HeyGen; não editar .sh com rodada em execução — fonte: CLAUDE.md

## Arquivos alterados
- `guia/index.html`, `README.md`, `.github/workflows/pages.yml`, `capa/capa.png`
- Fora do projeto: `~/projetos/output/posts-telegram/2026-12-12-imobviral.md`

## Memória e regras duráveis tocadas
- `~/projetos/wifi/revisor-falhas.md` — reprovação do guia

## Verificação
- Rodado: teste de rolagem e botões em 360/390/1366 px → sem rolagem lateral, copiar e tema ok
- Não rodado: links externos e EN/ES — ainda não existem

## Estado em execução
- Processos em segundo plano: conferência do revisor (morre com a sessão; repetir se preciso)
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum

## Perguntas abertas e adiados
- Adiado: PLAYBOOK.md e explicavideo do projeto (marca VIDEO no guia)
- Adiado: fazer o checar.py comparar também os números da tela com o base.md

## Pela metade
- Publicação — parou em: conferência do guia PT — falta: en/es, READMEs en/es, repo, Pages, portal, VIBE, linha em ~/projetos/wifi/projetos.md

## Próxima ação exata
Com a conferência aprovada: traduzir, rodar pronto-para-revisar.py, criar o repo e publicar. Já aprovado pelo Nei.

## Mapa de retomada
- `CLAUDE.md`
- `README.md`
- `guia/index.html`

## Perguntas-teste
1. Qual é a tarefa atual e o critério de pronto? → publicar guia, portal e VIBE — fonte: só nesta conversa — chave: `portal`
2. Qual foi a última decisão e por quê? → botão principal assistir, por causa do revisor — fonte: guia/index.html — chave: `assistir`
3. O que não pode mudar? → tradução só pelo inema-traduz — fonte: ~/.claude/CLAUDE.md — chave: `inema-traduz`
4. O que está pela metade? → versões EN/ES — fonte: README.md — chave: `EN`
5. Qual é a próxima ação, por quê, e ela precisa de aprovação? → traduzir e publicar; já aprovado — fonte: só nesta conversa — chave: `traduzir`

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 83bce71fe471448533c73231610a66cc66110953 · branch: main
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
- `guia/assets/banner.jpg` · sha256:297db2aab716 · citado
- `guia/index.html` · sha256:d147facddfb0 · citado
- `README.md` · sha256:deb045b6b2c1 · citado
- `.github/workflows/pages.yml` · sha256:24698c6313cc · citado
- `capa/capa.png` · sha256:38c2d35b599c · citado
- `CLAUDE.md` · sha256:df8cd75d5773 · citado

### Repo do trabalho: /home/nmaldaner/projetos/radar-viral
- commit: d6e621a889df338d1ae4255af6054cd2d4bef50d · branch: main
- arquivos sujos: 0
- impressão de todos os sujos: e3b0c44298fc1c14
<!-- handoff-estado:fim -->
