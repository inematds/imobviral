# Playbook: Build a video radar for your industry

Start from scratch and get a new script each day covering what channels in your industry said on YouTube, with an original excerpt for every fact. You can also turn the script into a vertical video. This playbook uses imobviral, which covers the real estate market.

> **Tested on December 14, 2026.** Steps 1 through 6 were tested from an empty folder through script verification. Video assembly was tested with a prerecorded avatar. **Testing on another computer is still pending** for software installation, scheduling in step 7, and all advanced steps (8 through 10).

Start with the [guide](https://inematds.github.io/imobviral/guia/en/) to understand the project. Use the [README](README.en.md) to run an existing setup.

## 1. What you’ll build

An unattended routine that runs at 7 a.m.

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

The project has two parts. **Most people should stop after the first part**, which works on its own.

| Part | Steps | Result | Requirements |
|---|---|---|---|
| Research and scripting | 1–7 | A daily script with verified excerpts | Linux, free software, and a Claude or ChatGPT subscription |
| Video (advanced) | 8–10 | A vertical video up to 3 minutes long | A graphics card with about 8 GB of memory, three other projects, a recorded avatar, and the ability to adapt the code |

At INEMA, the second part runs unattended. It was built for INEMA’s computer. **Automatic upload to HeyGen requires code changes on another computer.** Step 8 uses an avatar video you generate on the HeyGen website.

## 2. Before you start

**Tested on December 14, 2026**, on Linux with Python 3.12, Node 24, and yt-dlp 2026.08.19.

On Ubuntu or Debian, run the following.

```bash
sudo apt install git curl python3 python3-yaml python3-numpy ffmpeg pipx
pipx install yt-dlp && pipx ensurepath
```

Install either [Claude Code](https://claude.com/claude-code) or [Codex](https://github.com/openai/codex) and sign in. Close and reopen your terminal, then run these checks.

```bash
git --version; ffmpeg -version | head -1; yt-dlp --version
python3 -c "import yaml, numpy; print('python ok')"
systemctl --user is-system-running
```

**Check** that the version checks show their versions and that `python ok` appears. The last command can return either `running` or `degraded`. If it returns an error, your Linux system lacks the systemd setup this guide uses for scheduling.

**Cost.** The software is free. The AI uses your existing subscription. The second part requires a paid HeyGen plan.

## 3. Folder tree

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

## 4. Step by step

🧠 You · ⚙️ Software · 🤖 AI

### Step 1. Download the project and choose which AI will write your scripts 🧠

```bash
mkdir -p ~/projetos ~/.config/inema && cd ~/projetos
git clone https://github.com/inematds/imobviral && cd imobviral
```

The project refers to the AI model as `EXECUTOR`. You set the actual model name in your own configuration file. To see the models available on your account, open `claude` or `codex` and type `/model`. Then save your settings.

```bash
cat > ~/.config/inema/modelos.env <<'FIM'
INEMA_CODEX_EXECUTOR=gpt-6.2-sol
INEMA_CODEX_EXECUTOR_EFFORT=medium
INEMA_CLAUDE_EXECUTOR=claude-opus-5-5
INEMA_CLAUDE_EXECUTOR_EFFORT=medium
FIM
```

The project uses Codex by default. **Run this command only if you use Claude.**

```bash
sed -i 's/^    motor: codex/    motor: claude/' auto/ia.yaml
```

The project looks for the AI executable at a fixed path. If the symlink for your tool is missing, create it.

```bash
mkdir -p ~/.local/bin ~/.npm-global/bin
[ -e ~/.local/bin/claude ] || ln -s "$(command -v claude)" ~/.local/bin/claude      # if you use Claude
[ -e ~/.npm-global/bin/codex ] || ln -s "$(command -v codex)" ~/.npm-global/bin/codex   # if you use Codex
```

**Check** that the AI replies `ok` to the command for your tool.

```bash
~/.local/bin/claude -p "Responda só: ok"
~/.npm-global/bin/codex exec "Responda só: ok"
```

Run the following commands from `~/projetos/imobviral`.

### Step 2. Run the tests ⚙️

```bash
(cd auto && python3 teste_roteiro_ia.py)
```

**Check** that the last lines say `Ran 10 tests` and `OK`.

### Step 3. Choose your channels 🧠 🤖

Keep the ten existing channels for testing. To find channels for your industry, paste this prompt into your AI.

```text
Read canais.json and pesquisa/influenciadores.md in this project. I want the same radar for <YOUR INDUSTRY>, for an audience of <WHO WILL WATCH>.
Suggest 15 YouTube channels in this industry. For each channel, use yt-dlp to check the dates and view counts of its five latest videos. Exclude channels that have been inactive for more than 30 days or only post promotional content.
Show a table with the channel name, URL, latest video date, and reason to include or exclude it. Wait until I choose the ten channels before changing any files.
```

Then ask the AI to save the ten approved channels to `canais.json` in the existing format. Use `"ativo": false` to pause a channel and keep it in the file.

**Check** that the command below shows all ten names. An error usually means a comma or quotation mark is missing.

```bash
python3 -c "import json; [print(c['nome']) for c in json.load(open('canais.json'))['canais'] if c['ativo']]"
```

### Step 4. List the videos and read a transcript ⚙️

```bash
python3 coleta/listar.py $(date -d '-5 day' +%Y%m%d) $(date +%Y%m%d) /tmp/videos.tsv
cut -f2,3,6,7 /tmp/videos.tsv | head
```

**Check** that the first line says `N vídeos entre … e …`. Checking all ten channels can take a few minutes. Pick an 11-character video ID from the second column.

```bash
TX=/tmp/legendas bash coleta/transcrever.sh CODIGO_DO_VIDEO
head -c 300 /tmp/legendas/CODIGO_DO_VIDEO/transcript.txt
```

**Check** for `ok CODIGO_DO_VIDEO (legenda)`, followed by the start of the transcript. Videos without captions require [inemavox](https://github.com/inematds/inemavox), which transcribes them on your GPU. The routine skips those videos if inemavox is unavailable.

### Step 5. Adapt the project to your industry 🧠 🤖

You can skip this step to test with real estate. **Come back here before publishing anything.** The copy and on-screen name belong to INEMA. To adapt the project to your industry, paste this prompt into your AI.

```text
Adapt this real estate project for <YOUR INDUSTRY>, for an audience of <WHO WILL WATCH>. My on-screen name is <YOUR NAME> and my closing call to action is <YOUR CALL TO ACTION>.
Read and update these files together:
- auto/roteiro.md, auto/roteiro-longo.md, and the instructions for each mode in auto/rodar.sh. Update the audience, examples, acronyms, branding, and closing call to action. Replace the section titled "Mercado imobiliário (regras duras)" with rules for my industry.
- auto/checar.py. It rejects scripts that omit "inema" from the final line, omit the disclaimer "Não é recomendação de investimento nem orientação jurídica", or use a different call to action. Update all three checks to use my call to action and the appropriate disclaimer for my industry.
- edicoes/referencia/roteiro.json, the example the AI follows. Update the name, branding, and call to action.
- motor/tag-nei.txt, motor/longo.html, motor/assets/cta.jpg, and motor/assets/avatar-teste.jpg. Replace INEMA’s on-screen name, branding, and photos.
- auto/publicar.sh. Update the channel and the CTX text used for the YouTube description.
Keep the rule that every excerpt must be copied verbatim from the transcript. Show me the list of changes before saving.
```

**Check** for leftovers from the original project. Every match should appear in a comment or filename.

```bash
grep -rniE "inema|imobili|maldaner|investimento" auto/*.md auto/checar.py auto/rodar.sh auto/publicar.sh motor/tag-nei.txt motor/longo.html edicoes/referencia/roteiro.json
```

### Step 6. Generate your first script and check the results 🤖 ⚙️

```bash
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh diario
tail edicoes/$(date +%F)-diario-validacao/rodada.log
```

`SO_ROTEIRO=1` stops before video production. `VALIDAR=1` uses a test folder and skips publishing. `SEM_BOT=1` skips notifications. The terminal can stay quiet for up to 20 minutes because all output goes to `rodada.log`.

**Check** that the log ends with `ok` and `só roteiro: …/roteiro.json`. The edition folder contains three files.

- `base.md` records each fact, who said it, and the original excerpt.
- `roteiro.json` contains the spoken lines and on-screen content.
- `legenda.txt` contains the title and publication copy.

Now test the excerpt check. Copy the edition, change one word inside a quoted excerpt in `base.md`, and run the checker.

```bash
cp -r edicoes/$(date +%F)-diario-validacao /tmp/teste-erro
nano /tmp/teste-erro/base.md
python3 auto/checar.py /tmp/teste-erro
```

**Check** for `PROBLEMA base.md: trecho NÃO está no transcript de …`.

In the December 14, 2026 test with ten videos, Claude took two and a half minutes and read about 366,000 tokens. Tokens measure text usage against your subscription limit. To use fewer tokens, lower `MAXV` in `auto/rodar.sh`. It sets the number of videos per run. With fewer than five videos, the summary covers fewer topics. If validation fails, the routine calls the AI again and doubles the usage.

**The check verifies that the excerpt appears in the original video.** Read the script before publishing to make sure it summarizes the excerpt accurately.

### Step 7. Get a script every day ⚙️

This schedule runs in script-only mode.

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

The last command lets the routine run while you’re signed out. The computer must stay on.

**Check** that `systemctl --user list-timers 'imobviral*'` shows the next run at 07:00. The timer runs Monday through Friday. After the next run, the script will be in `edicoes/<data>-diario-validacao/`.

To test the schedule right away, run `systemctl --user start imobviral-diario.service` and watch `rodada.log`.

After using a script, register the edition before 7 a.m. the next day. Otherwise, the same videos can appear again.

```bash
python3 auto/usados.py registrar edicoes/<data>-diario-validacao <data> diario
```

**This completes the first part.** Use `base.md` as a team briefing, or record yourself reading the script in `roteiro.json`.

### Step 8 (advanced). Assemble a video 🧠 ⚙️

The video assembly process uses the avatar’s audio to time each word. It needs a GPU and both projects below, even if all the source videos have captions.

Install [Node](https://nodejs.org) first.

```bash
cd ~/projetos
git clone https://github.com/inematds/inemavox
git clone https://github.com/inematds/cardshorts
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
```

Create a separate environment for inemavox inside its project folder. These commands download large files.

```bash
sudo apt install python3-venv libsndfile1
cd ~/projetos/inemavox
python3 -m venv venv && source venv/bin/activate
pip install torch torchvision torchaudio
pip install -r requirements.txt
python3 -c "import faster_whisper, numpy; print('ok')"
cd ~/projetos/imobviral
```

**Check** for `ok`. If the import check fails, video assembly stops at its first command. For GPU issues, see the [inemavox guide](https://github.com/inematds/inemavox/blob/main/INSTALL_LINUX.md). Skip the step that clones `dublar`, the project’s old name.

In each new terminal, run `source ~/projetos/inemavox/venv/bin/activate` before assembling a video. The project uses cardshorts as a library and requires only the clone.

Extract the spoken text.

```bash
E=edicoes/$(date +%F)-diario-validacao
mkdir -p $E/avatar
python3 -c "import json,sys; print(' '.join(f['fala'] for f in json.load(open(sys.argv[1]))['falas']))" $E/roteiro.json
```

Paste the text into HeyGen or record yourself reading it verbatim. Use your own avatar or one you have permission to use. Download the video at 1920×1080 with the face centered. Save it as `avatar/avatar.mp4` inside the edition folder. Then assemble the video.

```bash
python3 motor/retempo.py $E
python3 motor/gerar_cena.py $E --avatar
bash motor/compor_avatar.sh $E $E/video.mp4
ffprobe -v error -show_entries stream=width,height -show_entries format=duration -of compact $E/video.mp4
```

**Check** for `width=1080|height=1920` and a duration under 180 seconds. Watch the full video and make sure your name appears on screen. In our test, the final assembly command took 5 minutes for a 1-minute, 57-second video.

### Step 9 (advanced). Publish 🧠

Upload `video.mp4` through YouTube Studio. Set the first upload to **Unlisted**. The title is on the first line of `legenda.txt`. The remaining lines contain the description.

**Check** the link in a private browser window. Make sure the video plays, appears on the right channel, and lists the sources and your industry disclaimer in the description.

### Step 10 (advanced). Automate the full workflow 🧠 🤖

Manually approve several editions before you automate publishing. After this step, **videos go live without prior review**. Adapt these parts to run outside INEMA.

| Part | INEMA dependencies |
|---|---|
| HeyGen upload | `motor/avatar_heygen.sh` and [explicavideos](https://github.com/inematds/explicavideos) use the `TEMPLATE-AVATAR16` template, a browser profile signed in under `~/.cache/inemaccbot/`, the Playwright path, and virtual display `:99` to run the browser without a monitor. |
| Avatar download | explicavideos reads a HeyGen API key from `~/projetos/openpcbotv2/.env`. |
| YouTube | `auto/publicar.sh` uses [yt-pubx](https://github.com/inematds/yt-pubx), which needs your login and uses Codex to write the description. |
| Publishing queue | `RADAR_VIRAL=1` in all three `.service` files sends videos to an internal queue. Delete that line from each file. |
| Weekend | The Saturday and Sunday schedules also publish a 5- to 7-minute video. To skip it, add `Environment=SEM_LONGO=1` to both `.service` files. |

Ask your AI to adapt one line at a time. Test with `VALIDAR=1 SEM_LONGO=1` to keep publishing disabled. Once the tests pass, delete `so-roteiro.conf` from step 7 and run `systemctl --user daemon-reload`.

## 5. Monitor and stop the routine

| What you want to do | Command |
|---|---|
| Check whether it ran | `systemctl --user list-timers 'imobviral*'` |
| See what happened | `tail -40 edicoes/<edição>/rodada.log` |
| See why validation failed | `cat edicoes/<edição>/checar.log` |
| Skip a day | Stop the routine the day before using the command below, then turn it back on with `enable --now`. |
| Stop the routine | `systemctl --user disable --now imobviral-diario.timer` |

## 6. Troubleshooting

| What you see | Why it happens | What to do |
|---|---|---|
| `FileNotFoundError` for `modelos.env` | The file from step 1 is missing. | Create the file. |
| `outra rodada em andamento` | A previous run is still active, even if you interrupted it. | Run `fuser -v auto/.rodando` to identify the process. Wait for it to finish or stop it. |
| `claude.log` is empty | The AI is still writing. | Wait up to 15 minutes. |
| `o motor de IA … falhou ao escrever o roteiro` | You hit your subscription limit, your login expired, or the model name is wrong. | Read `claude.log` and repeat the check in step 1. |
| Codex hangs even on the step 1 check | On GNOME, Codex is waiting for the locked system keyring. | Open Passwords and Keys and unlock it. |
| `trecho NÃO está no transcript` on both attempts | The AI changed the wording while copying it, for example from “falo” to “fala”. | Fix the excerpt in `base.md` and follow the instructions below. |
| `menos de 5 canais em 2 dias` | It’s a weekend or holiday. | The routine automatically expands the search to five days. |
| The same video appears in the next script | Script-only runs leave videos unmarked. | Register the edition as shown in step 7. |
| A large number gets cut off on screen | The unit label is too long. | Shorten the unit label in `roteiro.json`. |

If you edited a script by hand, run the checker directly. If the edition has fewer than five topics, replace 5 with the actual count.

```bash
MIN_ASSUNTOS=5 python3 auto/checar.py edicoes/<edição>
```

The script is ready to use when the last line says `ok`. **Avoid rerunning `auto/rodar.sh` on the same day in the same mode**, even after you see `ok`. It deletes the script and asks the AI to write another one.

See [FALHAS.md](FALHAS.md) for other resolved issues.

## 7. Next steps

- **Cover another industry.** Repeat steps 3 and 5. The same engine already runs for law, accounting, health, finance, and soccer.
- **Run two radars on the same computer.** Copy the folder under a new name. In the copy, replace `imobviral` with the new name in `auto/rodar.sh`, `auto/checar.py`, and `coleta/transcrever.sh`. Update the filenames and contents of the files in `systemd/` as well. Create the `so-roteiro.conf` override from step 7 under the new service name. Otherwise, the new timer may run the original project or publish automatically.