# Playbook: construye un radar en video de tu sector

Empieza desde cero y consigue un guion nuevo cada día con lo que dijeron los canales de tu sector en YouTube. Cada dato incluye su fragmento original. Si quieres, puedes seguir hasta producir un video vertical. El ejemplo es imobviral, que cubre el mercado inmobiliario.

> **Probado el 14/12/2026:** desde cero, en una carpeta vacía, hasta verificar el guion (pasos 1 a 6). El montaje del video se probó con un avatar ya grabado. **Quedaron sin probar en otro equipo** la instalación de los programas, la programación del paso 7 y toda la parte avanzada (pasos 8 a 10).

Para entender el proyecto, empieza por la [guía](https://inematds.github.io/imobviral/guia/es/). Para usar lo que ya está configurado, consulta el [README](README.es.md).

## 1. Qué vas a construir

Una rutina que se ejecuta a las 7:00 sin que haya nadie frente al equipo:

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

El proyecto tiene dos partes. **La mayoría debería quedarse en la primera**, que ya funciona por sí sola.

| Parte | Pasos | Resultado | Requisitos |
|---|---|---|---|
| Investigación y guion | 1 a 7 | un guion diario con fragmentos verificados | Linux, programas gratuitos y una suscripción a Claude o ChatGPT |
| Video (avanzada) | 8 a 10 | video vertical de hasta 3 minutos | tarjeta gráfica de unos 8 GB, otros tres proyectos, un avatar grabado y disposición para adaptar el código |

En INEMA, toda la segunda parte se ejecuta automáticamente. Se diseñó para el equipo de INEMA. El envío automático a HeyGen **requiere cambiar el código para funcionar en otro equipo**. Por eso, en el paso 8 usas un avatar que tú mismo generas en el sitio.

## 2. Antes de empezar

**Probado el 14/12/2026** en Linux, con Python 3.12, Node 24 y yt-dlp 2026.08.19.

En Ubuntu o Debian:

```bash
sudo apt install git curl python3 python3-yaml python3-numpy ffmpeg pipx
pipx install yt-dlp && pipx ensurepath
```

Instala también una de las dos IA e inicia sesión con tu cuenta de [Claude Code](https://claude.com/claude-code) o [Codex](https://github.com/openai/codex). Cierra y vuelve a abrir la terminal. Comprueba todo de una vez:

```bash
git --version; ffmpeg -version | head -1; yt-dlp --version
python3 -c "import yaml, numpy; print('python ok')"
systemctl --user is-system-running
```

**Comprobación.** Debes ver las versiones y el mensaje `python ok`. En la última línea, sirven tanto `running` como `degraded`. Si da error, tu Linux carece de systemd, el programa que ejecuta las tareas programadas, y este manual requiere ese programa.

**Costo.** Los programas son gratuitos. La IA usa la suscripción que ya pagas. HeyGen es de pago y solo se usa en la segunda parte.

## 3. El árbol de carpetas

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

## 4. Paso a paso

Quién hace cada paso · 🧠 tú · ⚙️ programa · 🤖 IA.

### Paso 1. Descarga el proyecto y elige qué IA escribirá 🧠

```bash
mkdir -p ~/projetos ~/.config/inema && cd ~/projetos
git clone https://github.com/inematds/imobviral && cd imobviral
```

El proyecto usa el alias `EXECUTOR` para el modelo de IA. El nombre real se guarda en un archivo tuyo. Para ver los nombres disponibles en tu cuenta, abre `claude` o `codex` y escribe `/model`. Luego guarda la configuración:

```bash
cat > ~/.config/inema/modelos.env <<'FIM'
INEMA_CODEX_EXECUTOR=gpt-6.2-sol
INEMA_CODEX_EXECUTOR_EFFORT=medium
INEMA_CLAUDE_EXECUTOR=claude-opus-5-5
INEMA_CLAUDE_EXECUTOR_EFFORT=medium
FIM
```

El proyecto viene configurado para Codex. **Solo si usas Claude**, ejecuta:

```bash
sed -i 's/^    motor: codex/    motor: claude/' auto/ia.yaml
```

El programa busca la IA en una ruta fija. Si todavía falta el enlace simbólico de la IA que usas, créalo:

```bash
mkdir -p ~/.local/bin ~/.npm-global/bin
[ -e ~/.local/bin/claude ] || ln -s "$(command -v claude)" ~/.local/bin/claude      # si usas Claude
[ -e ~/.npm-global/bin/codex ] || ln -s "$(command -v codex)" ~/.npm-global/bin/codex   # si usas Codex
```

**Comprobación.** La IA responde `ok` a uno de estos comandos:

```bash
~/.local/bin/claude -p "Responda só: ok"
~/.npm-global/bin/codex exec "Responda só: ok"
```

Ejecuta los siguientes comandos desde `~/projetos/imobviral`.

### Paso 2. Ejecuta las pruebas ⚙️

```bash
(cd auto && python3 teste_roteiro_ia.py)
```

**Comprobación.** Las últimas líneas dicen `Ran 10 tests` y `OK`.

### Paso 3. Elige los canales 🧠 🤖

Para la prueba, conserva los diez que ya vienen. Para tu sector, pega este pedido en tu IA:

```text
Lee canais.json y pesquisa/influenciadores.md de este proyecto. Quiero el mismo radar para el sector <TU SECTOR>. El público es <QUIÉN LO VERÁ>.
Sugiere 15 canales de YouTube de ese sector. Para cada uno, usa yt-dlp para ver la fecha de los últimos 5 videos y cuántas visualizaciones tienen. Descarta los canales que llevan más de 30 días sin publicar y los que solo hacen publicidad.
Muestra una tabla con el nombre, la dirección del canal, la fecha del último video y el motivo para incluirlo o descartarlo. Espera a que yo elija los diez antes de modificar archivos.
```

Después, pide que guarde los diez aprobados en `canais.json` con el mismo formato. Para pausar un canal sin borrarlo, usa `"ativo": false`.

**Comprobación.** El comando de abajo muestra los diez nombres. Si da error, falta una coma o alguna comilla en el archivo.

```bash
python3 -c "import json; [print(c['nome']) for c in json.load(open('canais.json'))['canais'] if c['ativo']]"
```

### Paso 4. Lista los videos y lee los subtítulos de uno ⚙️

```bash
python3 coleta/listar.py $(date -d '-5 day' +%Y%m%d) $(date +%Y%m%d) /tmp/videos.tsv
cut -f2,3,6,7 /tmp/videos.tsv | head
```

**Comprobación.** La primera línea dice `N vídeos entre … e …`. Consultar los diez canales puede llevar unos minutos. Luego toma de la segunda columna un código de video de 11 caracteres:

```bash
TX=/tmp/legendas bash coleta/transcrever.sh CODIGO_DO_VIDEO
head -c 300 /tmp/legendas/CODIGO_DO_VIDEO/transcript.txt
```

**Comprobación.** Aparece `ok CODIGO_DO_VIDEO (legenda)` y luego el inicio de lo que se dijo. Si un video carece de subtítulos, necesitas [inemavox](https://github.com/inematds/inemavox) para transcribirlo en tu tarjeta gráfica. Sin ese programa, el video queda fuera.

### Paso 5. Adapta el proyecto a tu sector 🧠 🤖

Para probar con el mercado inmobiliario, puedes saltarte este paso. **Vuelve aquí antes de publicar**. Los textos y el nombre que aparece en pantalla son de INEMA. Para tu sector, pega esto en tu IA:

```text
Adapta este proyecto del mercado inmobiliario al sector <TU SECTOR> para el público <QUIÉN LO VERÁ>. Mi nombre en pantalla es <TU NOMBRE> y la invitación final es <TU INVITACIÓN>.
Lee y ajusta en conjunto:
- auto/roteiro.md, auto/roteiro-longo.md y las instrucciones de cada modo en auto/rodar.sh: público, ejemplos, siglas, marca, invitación final y la sección "Mercado imobiliário (regras duras)", que debes sustituir por las precauciones de mi sector.
- auto/checar.py: rechaza el guion si falta "inema" en la última intervención, si falta el aviso "Não é recomendação de investimento nem orientação jurídica" o si la invitación es distinta. Adapta esas tres comprobaciones a mi invitación y al aviso adecuado para mi sector.
- edicoes/referencia/roteiro.json, que sirve como modelo para la IA: nombre, marca e invitación.
- motor/tag-nei.txt, motor/longo.html, motor/assets/cta.jpg y motor/assets/avatar-teste.jpg: nombre, marca y fotos de INEMA que aparecen en pantalla.
- auto/publicar.sh: el canal y el texto CTX, que se convierte en la descripción en YouTube.
Mantén la regla de copiar cada fragmento literalmente de la transcripción. Muéstrame la lista de cambios antes de guardar.
```

**Comprobación.** Busca lo que quede del proyecto original. Cada línea que aparezca debe ser solo un comentario o un nombre de archivo:

```bash
grep -rniE "inema|imobili|maldaner|investimento" auto/*.md auto/checar.py auto/rodar.sh auto/publicar.sh motor/tag-nei.txt motor/longo.html edicoes/referencia/roteiro.json
```

### Paso 6. Genera el primer guion y comprueba el resultado 🤖 ⚙️

```bash
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh diario
tail edicoes/$(date +%F)-diario-validacao/rodada.log
```

`SO_ROTEIRO=1` detiene el proceso antes de generar el video. `VALIDAR=1` usa una carpeta de prueba y omite la publicación. `SEM_BOT=1` desactiva el envío de mensajes. La terminal puede quedar en silencio hasta 20 minutos porque todo queda en `rodada.log`.

**Comprobación.** El registro termina con una línea `ok` y otra `só roteiro: …/roteiro.json`. La carpeta de la edición contiene tres archivos:

- `base.md` reúne cada dato, quién lo dijo y el fragmento original.
- `roteiro.json` contiene lo que se dice y lo que aparece en pantalla.
- `legenda.txt` contiene el título y el texto de la publicación.

Ahora comprueba que la verificación funciona. Copia la edición, cambia una palabra en un fragmento entre comillas de `base.md` y ejecuta:

```bash
cp -r edicoes/$(date +%F)-diario-validacao /tmp/teste-erro
nano /tmp/teste-erro/base.md
python3 auto/checar.py /tmp/teste-erro
```

**Comprobación.** Aparece `PROBLEMA base.md: trecho NÃO está no transcript de …`.

En la prueba del 14/12/2026, con diez videos y Claude, la IA tardó dos minutos y medio y leyó unos 366 mil tokens. Los tokens miden el texto que consume el cupo de tu suscripción. Para gastar menos, reduce `MAXV` en `auto/rodar.sh`. Es el número de videos por ejecución. Con menos de cinco videos, el resumen incluye menos temas. Si el guion falla la verificación, el programa vuelve a llamar a la IA y el consumo se duplica.

**Alcance de la verificación.** Confirma que el fragmento existe en el video original. Lee el guion antes de publicar para comprobar que lo que se dice resume bien el fragmento.

### Paso 7. Recibe un guion por día ⚙️

Esta tarea programada solo genera el guion:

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

La última línea permite que la rutina se ejecute con tu sesión cerrada. El equipo debe estar encendido.

**Comprobación.** `systemctl --user list-timers 'imobviral*'` muestra la próxima ejecución, a las 07:00, de lunes a viernes. Al día siguiente, encontrarás el guion en `edicoes/<data>-diario-validacao/`.

Para probar la tarea sin esperar al día siguiente, ejecuta `systemctl --user start imobviral-diario.service` y sigue el registro `rodada.log`.

Después de usar un guion, registra la edición antes de las 7:00 del día siguiente. Si omites este paso, pueden volver a aparecer los mismos videos:

```bash
python3 auto/usados.py registrar edicoes/<data>-diario-validacao <data> diario
```

**Aquí termina la primera parte.** Usa `base.md` como boletín para tu equipo o graba tú mismo el texto de `roteiro.json`.

### Paso 8 (avanzado). Monta un video 🧠 ⚙️

El montaje analiza el audio del avatar para saber cuándo se dice cada palabra. Por eso requiere los dos proyectos de abajo y una tarjeta gráfica, incluso si todos los videos tienen subtítulos.

Instala primero [Node](https://nodejs.org).

```bash
cd ~/projetos
git clone https://github.com/inematds/inemavox
git clone https://github.com/inematds/cardshorts
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
```

inemavox usa un entorno separado para sus programas. Créalo dentro de su carpeta. Las descargas son grandes:

```bash
sudo apt install python3-venv libsndfile1
cd ~/projetos/inemavox
python3 -m venv venv && source venv/bin/activate
pip install torch torchvision torchaudio
pip install -r requirements.txt
python3 -c "import faster_whisper, numpy; print('ok')"
cd ~/projetos/imobviral
```

**Comprobación.** Aparece `ok`. En caso contrario, el montaje se detiene en el primer comando. Si tienes problemas con la tarjeta gráfica, consulta la [guía de inemavox](https://github.com/inematds/inemavox/blob/main/INSTALL_LINUX.md). Salta la parte que descarga el repositorio `dublar`, el nombre anterior del proyecto.

En cada terminal nueva, activa el entorno antes de montar con `source ~/projetos/inemavox/venv/bin/activate`. cardshorts se usa solo como biblioteca y basta con clonar su repositorio.

Obtén el texto de la narración:

```bash
E=edicoes/$(date +%F)-diario-validacao
mkdir -p $E/avatar
python3 -c "import json,sys; print(' '.join(f['fala'] for f in json.load(open(sys.argv[1]))['falas']))" $E/roteiro.json
```

Pega el texto en HeyGen o grábate leyéndolo tal cual. Usa un avatar tuyo o de alguien que te haya dado permiso. Descarga el video en 1920×1080, con el rostro centrado, y guárdalo como `avatar/avatar.mp4` dentro de la edición. Luego monta el video:

```bash
python3 motor/retempo.py $E
python3 motor/gerar_cena.py $E --avatar
bash motor/compor_avatar.sh $E $E/video.mp4
ffprobe -v error -show_entries stream=width,height -show_entries format=duration -of compact $E/video.mp4
```

**Comprobación.** La salida muestra `width=1080|height=1920` y una duración inferior a 180 segundos. Mira el video completo y comprueba que tu nombre aparece en pantalla. En nuestra prueba, el último comando de montaje tardó 5 minutos para un video de 1 min 57 s.

### Paso 9 (avanzado). Publica 🧠

Sube `video.mp4` a YouTube Studio como **no listado** la primera vez. El título está en la primera línea de `legenda.txt` y la descripción, en las demás.

**Comprobación.** Abre el enlace en una ventana de incógnito. Comprueba que el video se reproduce, que está en el canal correcto y que la descripción incluye las fuentes y el aviso de tu sector.

### Paso 10 (avanzado). Automatiza todo 🧠 🤖

Este paso solo tiene sentido después de aprobar varias ediciones a mano. A partir de aquí, **el video se publica sin revisión previa**. Fuera de INEMA, quedan estos ajustes:

| Parte | Qué depende de INEMA |
|---|---|
| Envío a HeyGen | `motor/avatar_heygen.sh` y [explicavideos](https://github.com/inematds/explicavideos) dependen del modelo `TEMPLATE-AVATAR16`, de la sesión del navegador guardada en `~/.cache/inemaccbot/`, de la ruta de Playwright y de la pantalla virtual `:99`, que permite abrir el navegador sin monitor |
| Descarga del avatar | explicavideos lee una clave de la API de HeyGen en `~/projetos/openpcbotv2/.env` |
| YouTube | `auto/publicar.sh` usa [yt-pubx](https://github.com/inematds/yt-pubx), que necesita tu sesión iniciada y Codex para escribir la descripción |
| Cola de publicación | la línea `RADAR_VIRAL=1` de los tres `.service` envía el video a una cola interna. Elimínala |
| Fin de semana | las tareas de sábado y domingo también publican un video largo de 5 a 7 minutos. Para evitarlo, añade `Environment=SEM_LONGO=1` a ambos `.service` |

Pide a tu IA que adapte una línea a la vez y prueba con `VALIDAR=1 SEM_LONGO=1`, que omite la publicación. Solo después borra `so-roteiro.conf` del paso 7 y ejecuta `systemctl --user daemon-reload`.

## 5. Supervisa y detén la rutina

| Qué quieres hacer | Comando |
|---|---|
| ver si se ejecutó | `systemctl --user list-timers 'imobviral*'` |
| ver qué pasó | `tail -40 edicoes/<edição>/rodada.log` |
| ver por qué se rechazó | `cat edicoes/<edição>/checar.log` |
| saltarte un día | detén la rutina la víspera con el comando de abajo y vuelve a activarla después con `enable --now` |
| detener la rutina | `systemctl --user disable --now imobviral-diario.timer` |

## 6. Si algo falla

| Qué aparece | Por qué | Qué hacer |
|---|---|---|
| `FileNotFoundError` con `modelos.env` | falta el archivo del paso 1 | crea el archivo |
| `outra rodada em andamento` | una ejecución anterior sigue abierta, aunque la hayas interrumpido | `fuser -v auto/.rodando` muestra qué proceso sigue activo. Espera o ciérralo |
| `claude.log` está vacío | la IA sigue escribiendo | espera hasta 15 minutos |
| `o motor de IA … falhou ao escrever o roteiro` | alcanzaste el límite de la suscripción, tu sesión caducó o el nombre del modelo es incorrecto | lee `claude.log` y repite la comprobación del paso 1 |
| Codex se queda sin responder incluso en la prueba del paso 1 | en GNOME, el depósito de contraseñas del sistema está bloqueado y Codex espera a que se desbloquee | abre la aplicación Contraseñas y claves y desbloquéalo |
| `trecho NÃO está no transcript` en ambos intentos | la IA corrigió lo que se dijo al copiarlo, por ejemplo, cambió «falo» por «fala» | corrige el fragmento en `base.md` y sigue las instrucciones debajo de la tabla |
| `menos de 5 canais em 2 dias` | fin de semana o feriado | el programa amplía la búsqueda a 5 días automáticamente |
| el mismo video vuelve a salir en el siguiente guion | la rutina que solo genera el guion deja los videos sin marcar como usados | registra lo que usaste, como en el paso 7 |
| una cifra grande aparece cortada en pantalla | la unidad es demasiado larga | acorta la unidad en `roteiro.json` |

¿Corregiste un guion a mano? Verifícalo sin llamar a la IA. Si la edición tiene menos de cinco temas, sustituye el 5 por el número de temas:

```bash
MIN_ASSUNTOS=5 python3 auto/checar.py edicoes/<edição>
```

Cuando la última línea sea `ok`, el guion está listo para usar. **Evita volver a ejecutar `auto/rodar.sh` el mismo día y en el mismo modo**, incluso después de ver `ok`. El programa borra el guion y pide otro a la IA.

Consulta otros fallos ya resueltos en [FALHAS.md](FALHAS.md).

## 7. Próximos pasos

- **Otro sector.** Repite los pasos 3 y 5. El mismo motor ya funciona para derecho, contabilidad, salud, finanzas y fútbol.
- **Dos radares en el mismo equipo.** Copia la carpeta con otro nombre. En la copia, sustituye `imobviral` por el nombre nuevo en `auto/rodar.sh`, `auto/checar.py` y `coleta/transcrever.sh`. Haz lo mismo en el nombre y el contenido de los archivos de `systemd/`. Crea también el `so-roteiro.conf` del paso 7 con el nombre nuevo. Si omites estos cambios, la tarea programada de la copia puede ejecutar el proyecto original o publicar automáticamente.