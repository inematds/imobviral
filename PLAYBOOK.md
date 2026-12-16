# Playbook: construa um radar em vídeo do seu setor

Do zero até um roteiro novo por dia com o que os canais do seu setor disseram no YouTube, com o trecho original de cada fato. Quem quiser segue até o vídeo vertical. O exemplo é o imobviral, que cobre o mercado imobiliário.

> **Testado em 14/12/2026:** do zero, numa pasta vazia, até o roteiro conferido (passos 1 a 6). A montagem do vídeo foi testada com um avatar já gravado. **Não foram testados em outro computador:** a instalação dos programas, o horário do passo 7 e toda a parte avançada (passos 8 a 10).

Para entender o projeto, comece pelo [guia](https://inematds.github.io/imobviral/guia/). Para operar o que já está montado, use o [README](README.md).

## 1. O que você vai construir

Uma rotina que roda às 7h, sem ninguém no computador:

```mermaid
flowchart LR
  A[canais.json] --> B[Lista os vídeos novos]
  B --> C[Lê as legendas]
  C --> D[IA escreve o roteiro]
  D --> E{Os trechos existem no original?}
  E -- não, 1ª vez --> D
  E -- não, 2ª vez --> F[Não sai vídeo]
  E -- sim --> G[Avatar e montagem]
  G --> H[Fila de publicação]
```

O projeto tem duas metades. **A maioria das pessoas deve parar na primeira**, que já funciona sozinha.

| Metade | Passos | Resultado | O que pede |
|---|---|---|---|
| Pesquisa e roteiro | 1 a 7 | todo dia, um roteiro com os trechos conferidos | Linux, programas gratuitos e assinatura do Claude ou do ChatGPT |
| Vídeo (avançada) | 8 a 10 | vídeo vertical de até 3 minutos | placa de vídeo com cerca de 8 GB, outros três projetos, um avatar gravado e disposição para adaptar código |

No INEMA, a segunda metade roda inteira sem ninguém. Ela foi feita para a máquina do INEMA, e o envio automático ao HeyGen **não funciona em outro computador sem mudar o código**. Por isso o passo 8 usa um avatar que você mesmo gera no site.

## 2. Antes de começar

**Testado em 14/12/2026**, em Linux, com Python 3.12, Node 24 e yt-dlp 2026.08.19.

Num Ubuntu ou Debian:

```bash
sudo apt install git curl python3 python3-yaml python3-numpy ffmpeg pipx
pipx install yt-dlp && pipx ensurepath
```

Instale também uma das duas IAs e entre com a sua conta: [Claude Code](https://claude.com/claude-code) ou [Codex](https://github.com/openai/codex). Feche e abra o terminal, e confira tudo de uma vez:

```bash
git --version; ffmpeg -version | head -1; yt-dlp --version
python3 -c "import yaml, numpy; print('python ok')"
systemctl --user is-system-running
```

**Confira:** cada linha mostra uma versão e aparece `python ok`. Na última, `running` e `degraded` servem. Se ela der erro, o seu Linux não usa o systemd, o programa que liga os horários, e este manual não serve para ele.

**Custo:** os programas são gratuitos. A IA usa a assinatura que você já paga. O HeyGen, só na segunda metade, é pago.

## 3. A árvore de pastas

```text
imobviral/
├── canais.json               os canais que o radar acompanha
├── coleta/
│   ├── listar.py             lista os vídeos de um período
│   ├── transcrever.sh        pega a legenda; sem legenda, transcreve no seu computador
│   └── legenda_yt.py         transforma a legenda do YouTube em texto
├── auto/
│   ├── rodar.sh              a rodada completa, do começo ao fim
│   ├── roteiro.md            as regras do vídeo curto
│   ├── roteiro-longo.md      as regras do vídeo longo do fim de semana
│   ├── ia.yaml               qual IA escreve cada roteiro
│   ├── roteiro_ia.py         chama a IA e grava os arquivos
│   ├── ia_motor.py           sabe conversar com o Claude e com o Codex
│   ├── checar.py             confere trechos, tamanho e avisos
│   ├── usados.py             lembra os vídeos já citados
│   ├── longo.sh              monta o vídeo longo
│   └── publicar.sh           entrega o vídeo pronto
├── motor/                    avatar, cenas e montagem
├── systemd/                  os horários
├── pesquisa/influenciadores.md   por que cada canal entrou ou saiu
└── edicoes/AAAA-MM-DD-modo/  tudo o que cada rodada produziu
```

## 4. Passo a passo

Quem faz: 🧠 você · ⚙️ programa · 🤖 IA.

### Passo 1. Baixe o projeto e diga qual IA vai escrever 🧠

```bash
mkdir -p ~/projetos ~/.config/inema && cd ~/projetos
git clone https://github.com/inematds/imobviral && cd imobviral
```

O projeto chama o modelo de IA pelo apelido `EXECUTOR`. O nome verdadeiro fica num arquivo seu. Para ver os nomes disponíveis na sua conta, abra o `claude` ou o `codex` e digite `/model`. Depois grave:

```bash
cat > ~/.config/inema/modelos.env <<'FIM'
INEMA_CODEX_EXECUTOR=gpt-6.2-sol
INEMA_CODEX_EXECUTOR_EFFORT=medium
INEMA_CLAUDE_EXECUTOR=claude-opus-5-5
INEMA_CLAUDE_EXECUTOR_EFFORT=medium
FIM
```

O projeto vem ajustado para o Codex. **Só se você usa o Claude**, rode:

```bash
sed -i 's/^    motor: codex/    motor: claude/' auto/ia.yaml
```

O programa procura a IA num lugar fixo. Crie o atalho da que você usa, se ele ainda não existir:

```bash
mkdir -p ~/.local/bin ~/.npm-global/bin
[ -e ~/.local/bin/claude ] || ln -s "$(command -v claude)" ~/.local/bin/claude      # quem usa o Claude
[ -e ~/.npm-global/bin/codex ] || ln -s "$(command -v codex)" ~/.npm-global/bin/codex   # quem usa o Codex
```

**Confira:** a IA responde `ok` a um destes comandos:

```bash
~/.local/bin/claude -p "Responda só: ok"
~/.npm-global/bin/codex exec "Responda só: ok"
```

Os próximos comandos partem de `~/projetos/imobviral`.

### Passo 2. Rode os testes ⚙️

```bash
(cd auto && python3 teste_roteiro_ia.py)
```

**Confira:** as últimas linhas dizem `Ran 10 tests` e `OK`.

### Passo 3. Escolha os canais 🧠 🤖

Para testar, mantenha os dez que já vêm. Para o seu setor, cole este pedido na sua IA:

```text
Leia canais.json e pesquisa/influenciadores.md deste projeto. Quero o mesmo radar para o setor: <SEU SETOR>, com o público: <QUEM VAI ASSISTIR>.
Sugira 15 canais do YouTube desse setor. Para cada um, use o yt-dlp para ver a data dos 5 últimos vídeos e quantas pessoas viram. Descarte canal parado há mais de 30 dias e canal que só faz propaganda.
Mostre uma tabela com nome, endereço do canal, data do último vídeo e o motivo de entrar ou sair. Não mude nenhum arquivo antes de eu escolher os dez.
```

Depois peça para gravar os dez aprovados no `canais.json`, no mesmo formato. Para pausar um canal sem apagar, use `"ativo": false`.

**Confira:** o comando abaixo mostra os dez nomes. Se der erro, falta uma vírgula ou aspas no arquivo.

```bash
python3 -c "import json; [print(c['nome']) for c in json.load(open('canais.json'))['canais'] if c['ativo']]"
```

### Passo 4. Liste os vídeos e leia uma legenda ⚙️

```bash
python3 coleta/listar.py $(date -d '-5 day' +%Y%m%d) $(date +%Y%m%d) /tmp/videos.tsv
cut -f2,3,6,7 /tmp/videos.tsv | head
```

**Confira:** a primeira linha diz `N vídeos entre … e …`. A consulta dos dez canais pode levar alguns minutos. Depois pegue um código de vídeo, com 11 caracteres, da segunda coluna:

```bash
TX=/tmp/legendas bash coleta/transcrever.sh CODIGO_DO_VIDEO
head -c 300 /tmp/legendas/CODIGO_DO_VIDEO/transcript.txt
```

**Confira:** aparece `ok CODIGO_DO_VIDEO (legenda)` e, em seguida, o começo da fala. Vídeo sem legenda precisa do [inemavox](https://github.com/inematds/inemavox), que transcreve na sua placa de vídeo. Sem ele, o vídeo fica de fora.

### Passo 5. Adapte ao seu setor 🧠 🤖

Para testar com imóveis, pule este passo, mas **não publique nada antes de voltar aqui**: os textos e o nome na tela são do INEMA. Para o seu setor, cole na sua IA:

```text
Adapte este projeto do mercado imobiliário para o setor <SEU SETOR>, com o público <QUEM VAI ASSISTIR>. Meu nome na tela é <SEU NOME> e o convite final é <SEU CONVITE>.
Leia e ajuste juntos:
- auto/roteiro.md, auto/roteiro-longo.md e as instruções de cada modo em auto/rodar.sh: público, exemplos, siglas, marca, convite final e a seção "Mercado imobiliário (regras duras)", trocada pelos cuidados do meu setor;
- auto/checar.py: ele reprova o roteiro sem "inema" na última fala, sem o aviso "Não é recomendação de investimento nem orientação jurídica" e com outro convite. Troque as três travas pelo meu convite e pelo aviso certo do meu setor;
- edicoes/referencia/roteiro.json, que serve de modelo para a IA: nome, marca e convite;
- motor/tag-nei.txt, motor/longo.html, motor/assets/cta.jpg e motor/assets/avatar-teste.jpg: nome, marca e fotos do INEMA que aparecem na tela;
- auto/publicar.sh: o canal e o texto CTX, que vira a descrição no YouTube.
Mantenha a regra de que cada trecho é cópia literal da transcrição. Mostre a lista de mudanças antes de gravar.
```

**Confira:** procure o que sobrou do projeto original. Cada linha que aparecer deve ser só comentário ou nome de arquivo:

```bash
grep -rniE "inema|imobili|maldaner|investimento" auto/*.md auto/checar.py auto/rodar.sh auto/publicar.sh motor/tag-nei.txt motor/longo.html edicoes/referencia/roteiro.json
```

### Passo 6. Gere o primeiro roteiro e veja a conferência 🤖 ⚙️

```bash
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh diario
tail edicoes/$(date +%F)-diario-validacao/rodada.log
```

`SO_ROTEIRO=1` para antes do vídeo. `VALIDAR=1` usa uma pasta de teste e não publica. `SEM_BOT=1` não envia mensagem. O terminal fica em silêncio por até 20 minutos, porque tudo vai para o `rodada.log`.

**Confira:** o log termina com uma linha `ok` e outra `só roteiro: …/roteiro.json`. Na pasta da edição ficam três arquivos:

- `base.md`: cada fato, quem disse e o trecho original;
- `roteiro.json`: as falas e o que aparece na tela;
- `legenda.txt`: o título e o texto da publicação.

Agora prove que a conferência funciona. Copie a edição, troque uma palavra dentro de um trecho entre aspas do `base.md` e rode:

```bash
cp -r edicoes/$(date +%F)-diario-validacao /tmp/teste-erro
nano /tmp/teste-erro/base.md
python3 auto/checar.py /tmp/teste-erro
```

**Confira:** aparece `PROBLEMA base.md: trecho NÃO está no transcript de …`.

No teste de 14/12/2026, com dez vídeos e o Claude, a IA levou 2 minutos e meio e leu cerca de 366 mil tokens, a medida de texto que desconta do limite da sua assinatura. Para gastar menos, diminua `MAXV` no `auto/rodar.sh`, que é o número de vídeos por rodada. Com menos de cinco, o resumo sai com menos assuntos. Se a conferência reprovar, a IA é chamada de novo e o gasto dobra.

**O limite dessa conferência:** ela prova que o trecho existe no vídeo original. Ela não julga se a fala resume bem o trecho. Leia o roteiro antes de publicar.

### Passo 7. Receba um roteiro por dia ⚙️

Este horário faz só o roteiro. Ele não gera vídeo nem publica:

```bash
mkdir -p ~/.config/systemd/user/imobviral-diario.service.d
cp systemd/imobviral-diario.* ~/.config/systemd/user/
cat > ~/.config/systemd/user/imobviral-diario.service.d/so-roteiro.conf <<'FIM'
[Service]
Environment=SO_ROTEIRO=1 VALIDAR=1 SEM_BOT=1 SEM_LONGO=1
FIM
systemctl --user daemon-reload
systemctl --user enable --now imobviral-diario.timer
loginctl enable-linger
```

A última linha deixa a rotina rodar com a sua sessão fechada. O computador precisa estar ligado.

**Confira:** `systemctl --user list-timers 'imobviral*'` mostra o próximo horário, às 07:00, de segunda a sexta. No dia seguinte, o roteiro está em `edicoes/<data>-diario-validacao/`.

Para testar o horário sem esperar o dia seguinte, rode `systemctl --user start imobviral-diario.service` e acompanhe o `rodada.log`.

Depois de usar um roteiro, registre a edição antes das 7h do dia seguinte. Sem isso, os mesmos vídeos podem voltar no dia seguinte:

```bash
python3 auto/usados.py registrar edicoes/<data>-diario-validacao <data> diario
```

**Aqui termina a primeira metade.** Use o `base.md` como boletim da equipe, ou grave você mesmo o texto do `roteiro.json`.

### Passo 8 (avançado). Monte um vídeo 🧠 ⚙️

A montagem escuta o avatar para saber a hora de cada palavra. Por isso ela exige os dois projetos abaixo e a placa de vídeo, mesmo quando todos os vídeos têm legenda.

Instale antes o [Node](https://nodejs.org).

```bash
cd ~/projetos
git clone https://github.com/inematds/inemavox
git clone https://github.com/inematds/cardshorts
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
```

O inemavox usa um ambiente separado para os programas dele. Crie esse ambiente dentro da pasta dele. São downloads grandes:

```bash
sudo apt install python3-venv libsndfile1
cd ~/projetos/inemavox
python3 -m venv venv && source venv/bin/activate
pip install torch torchvision torchaudio
pip install -r requirements.txt
python3 -c "import faster_whisper, numpy; print('ok')"
cd ~/projetos/imobviral
```

**Confira:** aparece `ok`. Sem isso, a montagem para no primeiro comando. Problemas com a placa de vídeo estão no [guia do inemavox](https://github.com/inematds/inemavox/blob/main/INSTALL_LINUX.md); nele, pule a parte que baixa o repositório `dublar`, o nome antigo do projeto.

Em todo terminal novo, ligue o ambiente antes de montar: `source ~/projetos/inemavox/venv/bin/activate`. O cardshorts é usado só como biblioteca e não precisa de instalação.

Pegue o texto da fala:

```bash
E=edicoes/$(date +%F)-diario-validacao
mkdir -p $E/avatar
python3 -c "import json,sys; print(' '.join(f['fala'] for f in json.load(open(sys.argv[1]))['falas']))" $E/roteiro.json
```

Cole esse texto no HeyGen, ou grave você mesmo, lendo igual. Use um avatar seu ou de alguém que autorizou. Baixe em 1920×1080, com o rosto no centro, e salve como `avatar/avatar.mp4` dentro da edição. Depois monte:

```bash
python3 motor/retempo.py $E
python3 motor/gerar_cena.py $E --avatar
bash motor/compor_avatar.sh $E $E/video.mp4
ffprobe -v error -show_entries stream=width,height -show_entries format=duration -of compact $E/video.mp4
```

**Confira:** `width=1080|height=1920` e duração abaixo de 180 segundos. Assista inteiro e veja se o nome na tela é o seu. No nosso teste, o último comando de montagem levou 5 minutos para um vídeo de 1min57.

### Passo 9 (avançado). Publique 🧠

Envie o `video.mp4` pelo YouTube Studio, como **não listado** na primeira vez. O título está na primeira linha do `legenda.txt`, e a descrição, nas outras.

**Confira:** abra o link numa janela anônima. O vídeo toca, está no canal certo e a descrição traz as fontes e o aviso do seu setor.

### Passo 10 (avançado). Deixe tudo automático 🧠 🤖

Só faz sentido depois de várias edições aprovadas à mão. A partir daqui, **o vídeo vai ao ar sem ninguém assistir antes**. O que falta adaptar fora do INEMA:

| Parte | O que está preso ao INEMA |
|---|---|
| Envio ao HeyGen | `motor/avatar_heygen.sh` e o [explicavideos](https://github.com/inematds/explicavideos): modelo `TEMPLATE-AVATAR16`, navegador já logado em `~/.cache/inemaccbot/`, caminho do Playwright e a tela virtual `:99`, que deixa o navegador abrir sem monitor |
| Download do avatar | o explicavideos lê uma chave da API do HeyGen em `~/projetos/openpcbotv2/.env` |
| YouTube | `auto/publicar.sh` usa o [yt-pubx](https://github.com/inematds/yt-pubx), que precisa do seu login e do Codex para escrever a descrição |
| Fila de publicação | a linha `RADAR_VIRAL=1` dos três `.service` entrega o vídeo a uma fila interna; apague |
| Fim de semana | os horários de sábado e domingo também publicam um vídeo longo, de 5 a 7 minutos; para evitar, acrescente `Environment=SEM_LONGO=1` aos dois `.service` |

Peça à sua IA para adaptar uma linha por vez e teste com `VALIDAR=1 SEM_LONGO=1`, que nunca publica. Só então apague o `so-roteiro.conf` do passo 7 e rode `systemctl --user daemon-reload`.

## 5. Acompanhe e pare

| Você quer | Comando |
|---|---|
| ver se rodou | `systemctl --user list-timers 'imobviral*'` |
| ver o que aconteceu | `tail -40 edicoes/<edição>/rodada.log` |
| ver por que foi reprovado | `cat edicoes/<edição>/checar.log` |
| pular um dia | pare a rotina na véspera (linha abaixo) e religue depois com `enable --now` |
| parar a rotina | `systemctl --user disable --now imobviral-diario.timer` |

## 6. Quando der errado

| O que aparece | Por quê | O que fazer |
|---|---|---|
| `FileNotFoundError` com `modelos.env` | falta o arquivo do passo 1 | crie o arquivo |
| `outra rodada em andamento` | uma rodada anterior ainda está aberta, mesmo que você a tenha interrompido | `fuser -v auto/.rodando` mostra qual processo; espere ou encerre |
| o `claude.log` está vazio | a IA ainda está escrevendo | espere até 15 minutos |
| `o motor de IA … falhou ao escrever o roteiro` | limite da assinatura, login vencido ou nome de modelo errado | leia o `claude.log` e repita a conferência do passo 1 |
| o Codex não responde nem ao teste do passo 1 | no GNOME, o cofre de senhas do sistema está trancado, e o Codex espera por ele | abra o aplicativo Senhas e chaves e destranque |
| `trecho NÃO está no transcript` nas duas tentativas | a IA corrigiu a fala ao copiar, como "falo" que virou "fala" | acerte o trecho no `base.md` e siga as instruções abaixo da tabela |
| `menos de 5 canais em 2 dias` | fim de semana ou feriado | nada: o programa amplia a busca para 5 dias |
| o mesmo vídeo volta no roteiro seguinte | a rotina só de roteiro não marca os vídeos como usados | registre o que você usou, como no passo 7 |
| número grande cortado na tela | unidade longa demais | encurte a unidade no `roteiro.json` |

Corrigiu um roteiro à mão? Confira sem chamar a IA. Troque o 5 pelo número de assuntos da edição, se ela tiver menos:

```bash
MIN_ASSUNTOS=5 python3 auto/checar.py edicoes/<edição>
```

Quando a última linha for `ok`, o roteiro está pronto para usar. **Não rode o `auto/rodar.sh` de novo no mesmo dia e modo**, nem depois do `ok`: ele apaga o roteiro e pede outro à IA.

Outras falhas já resolvidas estão em [FALHAS.md](FALHAS.md).

## 7. Próximos passos

- **Outro setor:** repita os passos 3 e 5. O mesmo motor já roda para direito, contabilidade, saúde, finanças e futebol.
- **Dois radares no mesmo computador:** copie a pasta com outro nome. Na cópia, troque `imobviral` pelo nome novo em `auto/rodar.sh`, `auto/checar.py` e `coleta/transcrever.sh`. Faça o mesmo no nome e no conteúdo dos arquivos de `systemd/`. Crie também o `so-roteiro.conf` do passo 7 com o nome novo. Sem isso, o horário da cópia roda o projeto original ou publica sozinho.
