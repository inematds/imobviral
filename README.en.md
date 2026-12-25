# Real Estate Radar (imobviral)

[![Real Estate Radar](guia/assets/banner-en.jpg)](https://inematds.github.io/imobviral/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Real Estate Radar is a free program that reviews videos from ten real estate channels on YouTube and automatically puts together a summary of up to 3 minutes for real estate agents and real estate agency owners. Each fact comes with the speaker’s name, the channel, the date, and a quote that appears in the original video transcript. You only need YouTube to watch (videos are in Portuguese). To set up your own radar, you’ll need a Linux computer and a Claude or ChatGPT subscription.

## 📖 User guide

Find the overview and step-by-step instructions at **https://inematds.github.io/imobviral/guia/en/**

Build it from scratch for your industry (from an empty folder to a daily script): [PLAYBOOK.en.md](PLAYBOOK.en.md)

## Start by pasting this prompt into your AI assistant

```text
Read the repository at https://github.com/inematds/imobviral (README, CLAUDE.md, canais.json, and auto/roteiro.md). Explain in plain language what it does and what it needs to run. Wait for my approval before installing or changing anything.
```

## How much it costs

The guide and the kit are free. To build your own radar, you need a Linux computer with a graphics card and a Claude or ChatGPT subscription. HeyGen, only needed if you want a digital presenter, is paid separately: check the price on the official website. As it comes, the kit doesn't use any pay-per-use AI API.

- **🧠 AI:** Writes the short script and the long one from the transcripts. If the check fails, it writes again. Each write uses up part of your plan's limit.
- **⚙️ Software, no AI:** Lists the videos, gets the captions and checks the quotes. Transcribing videos without captions and putting the video together run on your computer and require a graphics card.
- **🔌 External service:** HeyGen: digital presenter, a paid and optional service. Pay-per-use AI APIs are available as an option, but they come turned off.

## What’s in the kit

This kit helps you turn new videos from the channels you choose into a summary script that shows who said what, when they said it, and the original quote for each fact. Here’s what you get:

**Main components**

- **[Channel list](canais.json)**: keeps track of the ten real estate market channels the radar follows. You can swap out, add, or pause channels.
- **[Video collection](coleta/)**: lists videos from the selected time period and downloads their YouTube captions. If captions are unavailable, it transcribes the videos using a separate INEMA program that you install.
- **[Script rules (in Portuguese)](auto/roteiro.md)**: tell the AI how to write the short and long videos by explaining each topic, citing the source, and avoiding promises of returns.
- **[Automated run](auto/rodar.sh)**: collects videos, writes the script, checks the quotes, and assembles the video in that order. In test mode, it stops after writing the script and skips publication.
- **[Quote check](auto/checar.py)**: looks for each quote in the transcript and flags any it can't find. It checks whether the quote appears and leaves it to you to judge whether the script summarizes the passage accurately.
- **[Video assembly](motor/)**: creates the scenes and puts them together with the digital presenter. It requires a graphics card, other INEMA projects, and some setup.

**What's included**

- **[Step-by-step guide](PLAYBOOK.en.md)**: takes you from an empty folder to a daily summary script, with ready-to-use prompts that help your AI adapt the radar to another industry.
- **[AI selection](auto/ia.yaml)**: lets you choose which AI writes each type of script, Claude or Codex (ChatGPT's AI), and how long it can take.
- **[Coverage history](auto/usados.py)**: tracks the videos cited in each edition it logs so the daily summary can avoid repeating them.
- **[Scheduling and publishing](systemd/)**: schedules the run for 7 a.m. and delivers the finished video. The YouTube upload was built for INEMA and needs to be adapted for your channel.
- **[Sample edition](edicoes/referencia/)**: shows the AI how to format the script and the table of facts using an example from finance.
- **[Channel research and tests (in Portuguese)](pesquisa/influenciadores.md)**: explain why each channel was added or removed and verify that the program saves the script correctly across ten tests.

---

## The process from start to finish

1. 🧠 **Sources** — Nei approves the channels in `canais.json`. The channel review is documented in [`pesquisa/influenciadores.md`](pesquisa/influenciadores.md).
2. ⚙️ **Schedule** — At 07:00, `systemd/imobviral-{diario,semanal,domingo}.timer` runs `auto/rodar.sh <modo>`.
3. ⚙️ **Video collection** — `coleta/listar.py` lists the videos from the period. `coleta/transcrever.sh` gets the YouTube captions or runs Whisper locally if captions are unavailable.
4. 🤖 **Script** — `auto/roteiro_ia.py` uses a subscription to write `base.md`, `roteiro.json`, and `legenda.txt`. The AI tool is set in `auto/ia.yaml`.
5. ⚙️ **Verification** — `auto/checar.py` looks for each quote from `base.md` in the transcript. If the check fails twice, the video is held back. The check only verifies that the quote appears in the transcript. The script rules and viewers help judge whether the quote reflects the speaker’s full remarks.
6. ⚙️ **Avatar and video** — `motor/avatar_heygen.sh` uses a HeyGen Studio subscription to create the avatar. `motor/gerar_cena.py` and `motor/compor_avatar.sh` render the video frame by frame.
7. ⚙️ **Publishing** — `auto/publicar.sh` marks the video as pending. Radar Viral runs every 5 min and sends the video to the `yt-pub-x3` queue, which publishes it in the next scheduled slot on the INEMA TDS channel (07, 10, 12, 16, or 20 h).
8. 🤖 **Saturday and Sunday** — A longer 16:9 video comes out alongside the short video (`auto/roteiro-longo.md` and `auto/longo.sh`).

```bash
auto/rodar.sh semanal                                         # full run (publishes)
VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal                   # sends only to the bot, skips YouTube
VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal      # stops after writing the script
REUSAR_ROTEIRO=1 VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal  # continues from the existing script
touch edicoes/<edição>/SEGURAR                                # puts an edition on hold
```

## Technical setup

Tested on Linux on 12/12/2026. The program relies on other public INEMA projects, all located in `~/projetos/`.

| What you’re doing | What you’ll need |
|---|---|
| Collecting videos | `yt-dlp`, `ffmpeg`, `python3` |
| Transcribing videos without captions | [inemavox](https://github.com/inematds/inemavox) (Whisper running locally on a GPU) |
| Writing the script | `claude` or `codex` signed in with a subscription (`auto/ia.yaml`) |
| Rendering the video | Node + Playwright/Chromium in `motor/` |
| Creating the avatar and longer video | [explicavideos](https://github.com/inematds/explicavideos), with a signed-in HeyGen profile and virtual display `:99` |
| Creating the photo version | [cardshorts](https://github.com/inematds/cardshorts) (locally generated narration and a soundtrack) |
| Sending a Telegram notification | [refazvideo](https://github.com/inematds/refazvideo) |
| Publishing | [yt-pubx](https://github.com/inematds/yt-pubx). The `yt-pub-x3` queue and `radar-viral` run on INEMA’s machine. |

```bash
cd ~/projetos && git clone https://github.com/inematds/imobviral
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal   # test run that only writes the script and skips avatar creation and delivery
tail -f edicoes/$(date +%F)-semanal-validacao/rodada.log
# enable the 07:00 schedule only after approving the test run
cp systemd/imobviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now imobviral-diario.timer imobviral-semanal.timer imobviral-domingo.timer
```

To cover a different topic, update `canais.json`, change the audience and rules in `auto/roteiro.md` and `auto/roteiro-longo.md`, and revise the required notice in `auto/checar.py`.

## Rules

- Include only facts and figures that appear in the transcript, and always say who provided them.
- Leave out promises of profits or guaranteed increases in property value. Exclude ads for courses, coaching, customer management software (CRM), or properties.
- Include “This is not investment or legal advice.” in every video.

MIT license. The quoted content belongs to the original channels, which are credited on screen. The channels do not sponsor or endorse the project.
