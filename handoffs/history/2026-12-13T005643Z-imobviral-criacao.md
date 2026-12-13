# Handoff — 2026-12-12 — imobviral pronto para publicar; gh sem login

## Projeto e escopo
`~/projetos/imobviral`, pedido do Nei: projeto novo, timer das 07:00 no lives1, portal e INEMA.VIBE. Também: `~/projetos/radar-viral`, `~/projetos/wifi`.

## Objetivo atual
Criar o repo público inematds/imobviral, Pages, portal e tópico no INEMA.VIBE. Pronto = 3 URLs do guia em 200, push no portal e link do tópico.

## Estado aceito
- [confirmed] Timers das 07:00 ligados e nicho no Radar — evidência: commit 5304b07 e commit d6e621a do radar-viral
- [confirmed] Guia e README em PT/EN/ES prontos e commitados — evidência: teste: pronto-para-revisar.py . --sem-rede → PRONTO
- [confirmed] PT aprovado pelo revisor (9), ES aprovado (9,3) — evidência: arquivo: guia/index.html
- [confirmed] EN reprovado só por "15 de 15" e "4 de 10"; trocados por "of" e conferidos por busca no arquivo — evidência: arquivo: guia/en/index.html

## Proposto / tentado, não confirmado
- [unverified] Criação do repo: gh respondeu 401 nas 3 contas (cofre gnome-keyring trancado desde 21:29)

## Decisões
- Não procurar outra credencial: quem destranca o cofre é o Nei
- Portal e VIBE só depois do guia no ar, para não publicar link quebrado
- Vídeo de validação fora do YouTube: a edição de domingo cobre quase a mesma semana

## Não fazer (restrições e travas)
- Não mexer no Vercel; não remover nada no Telegram sem aprovação individual — fonte: ~/.claude/CLAUDE.md
- Não usar a sessão do Telegram entre 23:20 e 23:55 — fonte: ~/.claude/skills/postar-telegram/SKILL.md
- Nenhuma API de modelo; não aceitar troca de plano do HeyGen — fonte: ~/.claude/CLAUDE.md

## Arquivos alterados
- `guia/`, `README.md`, `README.en.md`, `README.es.md`, `capa/capa.png`, `.github/workflows/pages.yml`
- Fora do projeto: `~/projetos/output/posts-telegram/2026-12-12-imobviral.md`, `~/projetos/wifi/LIMITES.md`

## Memória e regras duráveis tocadas
- `~/projetos/wifi/LIMITES.md` — gh sem login com o cofre trancado

## Verificação
- Rodado: teste de botões e rolagem em 360/390/1366 px nas 3 línguas → ok
- Não rodado: links externos e Pages — repo ainda não existe

## Estado em execução
- Processos em segundo plano: nenhum (só os timers)
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum

## Perguntas abertas e adiados
- Aberta: o Nei destrancar o cofre
- Adiado: PLAYBOOK.md, explicavideo do guia, checar.py comparar números da tela

## Pela metade
- Publicação — parou em: gh repo create (remote origin já configurado em HTTPS; trocar para SSH) — falta: repo, Pages, portal, traduções no portal, VIBE, ~/projetos/wifi/projetos.md

## Próxima ação exata
Com o gh logado: gh repo create público, Pages build_type=workflow, push por SSH, conferir 200, skill atualiza-portal, postar_topico.py no INEMA.VIBE com capa guia/assets/banner.jpg. Já aprovado pelo Nei.

## Mapa de retomada
- `CLAUDE.md`
- `README.md`
- `guia/index.html`

## Perguntas-teste
1. Qual é a tarefa atual e o critério de pronto? → publicar repo, portal e VIBE — fonte: só nesta conversa — chave: `portal`
2. Qual foi a última decisão e por quê? → esperar o Nei destrancar o cofre — fonte: ~/projetos/wifi/LIMITES.md — chave: `keyring`
3. O que não pode mudar? → só fato da transcrição no vídeo — fonte: README.md — chave: `transcrição`
4. O que está pela metade? → criação do repo — fonte: ~/projetos/wifi/LIMITES.md — chave: `repo`
5. Qual é a próxima ação, por quê, e ela precisa de aprovação? → gh repo create; já aprovado — fonte: só nesta conversa — chave: `gh`

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 62b132d3485109547bfeccbf624429f37d2e425d · branch: main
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
- `README.md` · sha256:deb045b6b2c1 · citado
- `README.en.md` · sha256:bc2df3a7fbed · citado
- `README.es.md` · sha256:c764105c8d94 · citado
- `capa/capa.png` · sha256:38c2d35b599c · citado
- `.github/workflows/pages.yml` · sha256:24698c6313cc · citado
- `CLAUDE.md` · sha256:df8cd75d5773 · citado
- `guia/index.html` · sha256:0481a8a283b1 · citado

### Repo do trabalho: /home/nmaldaner/projetos/radar-viral
- commit: d6e621a889df338d1ae4255af6054cd2d4bef50d · branch: main
- arquivos sujos: 0
- impressão de todos os sujos: e3b0c44298fc1c14

<!-- handoff-estado:fim -->
