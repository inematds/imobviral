# imobviral

Radar imobiliário em vídeo: o sistema lê o que os influenciadores do mercado imobiliário disseram no YouTube e monta um vídeo 9:16 para **corretores e donos de imobiliária**, com a fonte de cada fato na tela e o avatar do Nei comentando. Mesmo motor do [advviral](https://github.com/inematds/advviral).

## O processo, do início ao fim

1. 🧠 **Fontes:** o Nei aprova os canais de `canais.json` (validação em `pesquisa/influenciadores.md`).
2. ⚙️ **Coleta:** `coleta/listar.py` lista os vídeos do período; `coleta/transcrever.sh` pega a legenda do YouTube ou, sem ela, usa o Whisper local.
3. 🤖 **Roteiro:** `auto/roteiro_ia.py` (assinatura, motor em `auto/ia.yaml`) escreve `base.md`, `roteiro.json` e `legenda.txt`.
4. ⚙️ **Conferência:** `auto/checar.py` procura cada citação na transcrição. Reprovou duas vezes, o vídeo não sai.
5. ⚙️ **Avatar e vídeo:** `motor/avatar_heygen.sh` (estúdio HeyGen) e o render quadro a quadro.
6. ⚙️ **Entrega:** `auto/publicar.sh` manda ao lives1 ou, em validação, só ao bot v3.

```bash
auto/rodar.sh semanal                                   # rodada completa
VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal             # só para o bot v3, sem YouTube
VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal  # para depois do roteiro
REUSAR_ROTEIRO=1 VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal  # segue do roteiro pronto
```

Agenda (07:00, `systemd/`, instalada em 12/12/2026): diário de segunda a sexta, semanal no sábado, domingo no domingo. O vídeo pronto vai à fila do x3 e sai no próximo horário do lives1 (07, 10, 12, 16 ou 20 h).

## Regras

- Só entra fato ou número que está na transcrição, sempre atribuído.
- Sem promessa de ganho nem valorização certa. Propaganda de curso, mentoria, CRM ou imóvel fica fora.
- "Não é recomendação de investimento nem orientação jurídica." em todo vídeo.

Licença MIT. O conteúdo citado pertence aos canais de origem, creditados na tela.
