# CLAUDE.md — imobviral

Conta/autor: `inematds <inematds@gmail.com>`, repo `inematds/imobviral`. Fluxo e comandos: README.md. Base de cada edição: `edicoes/<ed>/base.md`. Clone do `~/projetos/advviral` (12/12/2026); irmãos no mesmo motor: finviral, saudeviral, contaviral, futviral.

- **Canal desde 29/12/2026 (Nei): lives12** (antes lives1), pela fila do x3 (`radar-viral/radar.json`). Vale sobre as notas de canal abaixo.
- Criado em 12/12/2026 a pedido do Nei: "crie um projeto novo chamado imobviral usando o advviral como referência e estilo … as fontes serão estas, valide para mim … crie um vídeo e me mande no v3, depois vamos publicar no portal e no inema.vibe, também vamos colocar no lives1".
- **Público: corretores de imóveis e donos ou gestores de imobiliária** (não é o consumidor nem o investidor).
- Canal: **lives1 (INEMA TDS)**, pelo Radar Viral (`radar.json`, `fila_x3: lives1`) e fila do x3. Vídeo, fontes e timer das 07:00 aprovados pelo Nei em 12/12/2026 ("coloque o cron automatico as 7 da manha publicando no lives1 ok aprovado").
- Fontes em `canais.json`; validação em `pesquisa/influenciadores.md`. A lista do Nei é de Instagram e a coleta lê YouTube: 4 dos 10 entraram e 6 são substitutos (`"origem"`). Nome novo só com ok dele.
- Transcrição: legenda do YouTube primeiro (`coleta/legenda_yt.py`), Whisper local só se não houver.
- Regras do nicho (roteiro e `checar.py`): trecho literal no base.md; tudo atribuído; sem promessa de ganho nem valorização certa; taxa, prazo e regra só como no transcript; propaganda (curso, mentoria, CRM, imóvel à venda) fora; "Não é recomendação de investimento nem orientação jurídica." obrigatório.
- Avatar: HeyGen pelo ESTÚDIO (`motor/avatar_heygen.sh`), títulos `IMOBVIRAL-…`. Oferta de troca de plano: sempre recusar.
- Referência de formato: `edicoes/referencia/` é de um projeto irmão; trocar por uma edição do imobviral aprovada pelo Nei.

## Lessons

- (Herdadas do motor.) Tratar por "você"; CTA só inema.club; números por extenso na fala; âncora `em` em palavra comum; título de assunto até 24 caracteres; não editar .sh com rodada em execução (copiar e trocar com `mv`); cadeia longa por `systemd-run --user`; voz mixada a -14 LUFS.
- Sigla nova falada no roteiro precisa entrar em `motor/narrar.py` (`_SIGLAS`) e `motor/gerar_cena.py` (`TELA`).
