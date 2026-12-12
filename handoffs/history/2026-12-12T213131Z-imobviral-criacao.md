# Criação do imobviral (radar imobiliário)

## Projeto e escopo
`~/projetos/imobviral`, clone do advviral. Pedido do Nei (12/12/2026): criar o projeto, validar as fontes coladas por ele, fazer um vídeo e mandar no v3; "depois vamos publicar" no portal e no INEMA.VIBE e colocar no lives1.

## Feito
- Repo git local criado (sem remoto, sem push). Regras do nicho em `auto/roteiro.md`, `auto/roteiro-longo.md`, `auto/checar.py`.
- Fontes validadas em `pesquisa/influenciadores.md`: 4 da lista entram, 6 são substitutos que aguardam ok do Nei (`canais.json`).
- Unit `imobviral-roteiro` disparada (VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1, semanal 2026-12-12). Saída em `edicoes/2026-12-12-semanal-validacao/`.

## Próxima ação
1. Ler `roteiro.json`, `base.md` e `checar.log` da edição.
2. Se bom: mesma rodada com REUSAR_ROTEIRO=1 e sem SO_ROTEIRO, por `systemd-run --user` (DISPLAY=:99), que gera o avatar e manda só ao v3.
3. Com ok do Nei: repo GitHub, guia, portal, INEMA.VIBE, entrada no `radar.json` (fila_x3 lives1) e timers das 07:00.

## Não fazer
- Não publicar no lives1, portal ou INEMA.VIBE antes do ok do Nei no vídeo e nas fontes (decisão desta sessão, pela palavra "depois" do pedido).
- Não editar `auto/rodar.sh` com rodada em execução. Não aceitar troca de plano do HeyGen.

## Perguntas-teste
- Quantas fontes são da lista do Nei? 4 (Machado, Altemir, Felt pelo Vlogs, Sophia).
- Para qual canal vai? lives1, só depois do ok.


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 881e5e3e06c9ed9e6a885430328bab9595b743a7 · branch: main
- arquivos sujos fora de handoffs/: 0
- `auto/roteiro.md` · sha256:88683c48a58f · citado
- `auto/roteiro-longo.md` · sha256:d64c990726d1 · citado
- `auto/checar.py` · sha256:952eed05ffa0 · citado
- `pesquisa/influenciadores.md` · sha256:9653aad5c3af · citado
- `canais.json` · sha256:7d66fccaecce · citado
- `auto/rodar.sh` · sha256:834357b64bf9 · citado
<!-- handoff-estado:fim -->
