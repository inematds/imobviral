# Radar Imobiliário (imobviral)

[![Radar Imobiliário](guia/assets/banner.jpg)](https://inematds.github.io/imobviral/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Radar Imobiliário é um programa gratuito que lê os vídeos de dez canais do mercado imobiliário no YouTube e monta, sozinho, um resumo de até 3 minutos para corretores e donos de imobiliária. Cada fato aparece com quem disse, o canal e a data, e precisa vir com um trecho que exista mesmo na transcrição do vídeo de origem. Para assistir, basta o YouTube. Para montar o seu próprio radar, você precisa de um computador com Linux e de uma assinatura do Claude ou do ChatGPT.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/imobviral/guia/**

Construir do zero, para o seu setor (da pasta vazia ao roteiro diário): [PLAYBOOK.md](PLAYBOOK.md)

## Comece colando este pedido na sua IA

```text
Leia o repositório https://github.com/inematds/imobviral (README, CLAUDE.md, canais.json e auto/roteiro.md). Me explique em linguagem simples o que ele faz e o que ele precisa para rodar. Não instale nem mude nada antes do meu sim.
```

## Quanto custa

O guia e o kit são gratuitos. Para montar o seu radar, você precisa de um computador com Linux e placa de vídeo e de uma assinatura do Claude ou do ChatGPT. O HeyGen, só para ter apresentador digital, é pago à parte: confira o preço no site oficial. Como vem, o kit não usa API de IA cobrada por uso.

- **🧠 IA:** Escreve o roteiro curto e o longo a partir das transcrições. Se a conferência reprovar, escreve de novo. Cada escrita gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** Lista os vídeos, pega as legendas e confere os trechos. Transcrever vídeo sem legenda e montar o vídeo rodam no seu computador e pedem placa de vídeo.
- **🔌 Serviço externo:** HeyGen: apresentador digital, serviço pago e opcional. APIs de IA que cobram por uso existem como opção, mas vêm desligadas.

## O que vem no kit

Este kit serve para transformar os vídeos novos dos canais que você escolher em um roteiro de resumo, com quem disse, a data e o trecho original de cada fato. Para isso, você recebe:

**As peças principais**

- **[Lista de canais](canais.json)**: guarda os dez canais do mercado imobiliário que o radar acompanha; você troca, inclui ou pausa cada um.
- **[Coleta dos vídeos](coleta/)**: lista os vídeos do período e pega a legenda; sem legenda, transcreve com outro programa do INEMA, instalado à parte.
- **[Regras do roteiro](auto/roteiro.md)**: dizem à IA como escrever o vídeo curto e o longo: explicar cada assunto, citar a fonte e não prometer ganho.
- **[Rodada automática](auto/rodar.sh)**: junta as etapas em ordem: coleta, roteiro, conferência e vídeo; no modo de teste, para no roteiro e não publica.
- **[Conferência dos trechos](auto/checar.py)**: procura cada trecho citado na transcrição e aponta o que não achou; não julga se a fala resume bem o trecho.
- **[Montagem do vídeo](motor/)**: cria as cenas e junta com o apresentador digital; pede placa de vídeo, outros projetos do INEMA e ajustes.

**O que vem junto**

- **[Manual passo a passo](PLAYBOOK.md)**: leva da pasta vazia ao roteiro diário, com pedidos prontos para a sua IA adaptar o radar a outro setor.
- **[Escolha da IA](auto/ia.yaml)**: define qual IA escreve cada tipo de roteiro, Claude ou Codex (a IA do ChatGPT), e quanto tempo ela pode levar.
- **[Memória do que já saiu](auto/usados.py)**: anota os vídeos citados nas edições registradas, para o resumo diário não repetir os mesmos.
- **[Horários e publicação](systemd/)**: marcam a rodada para as 7h e entregam o vídeo pronto; o envio ao YouTube foi feito para o INEMA e pede adaptação.
- **[Edição de exemplo](edicoes/referencia/)**: mostra à IA o formato certo do roteiro e da tabela de fatos; o exemplo é de finanças, não de imóveis.
- **[Pesquisa dos canais e testes](pesquisa/influenciadores.md)**: mostram por que cada canal entrou ou saiu e conferem, em dez testes, a parte que grava o roteiro.

---

## O processo, do início ao fim

1. 🧠 **Fontes:** o Nei aprova os canais de `canais.json` (validação em [`pesquisa/influenciadores.md`](pesquisa/influenciadores.md)).
2. ⚙️ **Agenda:** às 07:00, `systemd/imobviral-{diario,semanal,domingo}.timer` chama `auto/rodar.sh <modo>`.
3. ⚙️ **Coleta:** `coleta/listar.py` lista os vídeos do período; `coleta/transcrever.sh` pega a legenda do YouTube ou, sem ela, usa o Whisper local.
4. 🤖 **Roteiro:** `auto/roteiro_ia.py` (assinatura, motor em `auto/ia.yaml`) escreve `base.md`, `roteiro.json` e `legenda.txt`.
5. ⚙️ **Conferência:** `auto/checar.py` procura na transcrição cada trecho do `base.md`. Reprovou duas vezes, o vídeo não sai. Ele não compara a fala inteira com o trecho: isso fica com a regra do roteiro e com quem assiste.
6. ⚙️ **Avatar e vídeo:** `motor/avatar_heygen.sh` (estúdio HeyGen, assinatura) e o render quadro a quadro (`motor/gerar_cena.py`, `motor/compor_avatar.sh`).
7. ⚙️ **Entrega:** `auto/publicar.sh` deixa o vídeo pendente; o Radar Viral (a cada 5 min) leva à fila do `yt-pub-x3`, que publica no próximo horário do canal INEMA TDS (07, 10, 12, 16 ou 20 h).
8. 🤖 **Sábado e domingo:** além do curto, sai o longo 16:9 (`auto/roteiro-longo.md` e `auto/longo.sh`).

```bash
auto/rodar.sh semanal                                         # rodada completa (publica)
VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal                   # só para o bot, sem YouTube
VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal      # para depois do roteiro
REUSAR_ROTEIRO=1 VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal  # segue do roteiro pronto
touch edicoes/<edição>/SEGURAR                                # segura a publicação de uma edição
```

## Instalação técnica

Testado em Linux, em 12/12/2026. Não é um app isolado: ele usa outros projetos públicos do INEMA, todos em `~/projetos/`.

| Precisa para | O quê |
|---|---|
| Coleta | `yt-dlp`, `ffmpeg`, `python3` |
| Transcrição sem legenda | [inemavox](https://github.com/inematds/inemavox) (Whisper local, GPU) |
| Roteiro | `claude` ou `codex` logado na assinatura (`auto/ia.yaml`) |
| Render | Node + Playwright/Chromium em `motor/` |
| Avatar e longo | [explicavideos](https://github.com/inematds/explicavideos), com o perfil do HeyGen logado e tela virtual `:99` |
| Versão com foto | [cardshorts](https://github.com/inematds/cardshorts) (voz local e trilha) |
| Aviso no Telegram | [refazvideo](https://github.com/inematds/refazvideo) |
| Publicação | [yt-pubx](https://github.com/inematds/yt-pubx); a fila `yt-pub-x3` e o `radar-viral` são da máquina do INEMA |

```bash
cd ~/projetos && git clone https://github.com/inematds/imobviral
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal   # teste: só o roteiro, sem avatar nem envio
tail -f edicoes/$(date +%F)-semanal-validacao/rodada.log
# agenda das 07:00 (só depois de aprovar o teste)
cp systemd/imobviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now imobviral-diario.timer imobviral-semanal.timer imobviral-domingo.timer
```

O roteiro também precisa do arquivo `~/.config/inema/modelos.env`, com o nome do modelo da sua assinatura: veja o passo 1 do [PLAYBOOK.md](PLAYBOOK.md).

Para outro assunto: troque `canais.json`, o público e as regras em `auto/roteiro.md` e `auto/roteiro-longo.md`, e o aviso obrigatório em `auto/checar.py`.

## Regras

- Só entra fato ou número que está na transcrição, sempre atribuído.
- Sem promessa de ganho nem valorização certa. Propaganda de curso, mentoria, CRM ou imóvel fica fora.
- "Não é recomendação de investimento nem orientação jurídica." em todo vídeo.

Licença MIT. O conteúdo citado pertence aos canais de origem, creditados na tela. Os canais não patrocinam nem aprovam o projeto.
