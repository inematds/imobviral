# Radar Inmobiliario (imobviral)

[![Radar Inmobiliario](guia/assets/banner-es.jpg)](https://inematds.github.io/imobviral/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

El Radar Inmobiliario es un programa gratuito que revisa los videos de diez canales del mercado inmobiliario en YouTube y arma automáticamente un resumen de hasta 3 minutos para agentes inmobiliarios y dueños de inmobiliarias. Cada dato indica quién lo dijo, en qué canal y en qué fecha, y debe incluir un fragmento que aparezca en la transcripción del video original. Para ver los resúmenes, te basta con YouTube (los videos están en portugués). Para armar tu propio radar, necesitas una computadora con Linux y una suscripción a Claude o ChatGPT.

## 📖 Guía de uso

Guía completa (página de presentación e instrucciones paso a paso): **https://inematds.github.io/imobviral/guia/es/**

Constrúyelo desde cero para tu sector (de una carpeta vacía al guion diario): [PLAYBOOK.es.md](PLAYBOOK.es.md)

## Empieza pegando este mensaje en tu IA

```text
Lee el repositorio https://github.com/inematds/imobviral (README, CLAUDE.md, canais.json y auto/roteiro.md). Explícame en palabras sencillas qué hace y qué necesita para funcionar. No instales ni cambies nada hasta que te dé permiso.
```

## Cuánto cuesta

La guía y el kit son gratuitos. Para armar tu radar, necesitas una computadora con Linux y tarjeta de video y una suscripción a Claude o a ChatGPT. HeyGen, solo para tener presentador digital, se paga aparte: consulta el precio en el sitio oficial. Tal como viene, el kit no usa API de IA que cobre por uso.

- **🧠 IA:** Escribe el guion corto y el largo a partir de las transcripciones. Si la verificación lo rechaza, lo escribe de nuevo. Cada escritura gasta el límite de tu plan.
- **⚙️ Programa, sin IA:** Lista los videos, obtiene los subtítulos y verifica los fragmentos. Transcribir videos sin subtítulos y armar el video se ejecutan en tu computadora y requieren tarjeta de video.
- **🔌 Servicio externo:** HeyGen: presentador digital, servicio de pago y opcional. Las API de IA que cobran por uso existen como opción, pero vienen desactivadas.

## Qué incluye el kit

Este kit te ayuda a convertir los videos nuevos de los canales que elijas en un guion para el resumen, con quién dio cada dato, la fecha y el fragmento original. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Lista de canales](canais.json)**: guarda los diez canales del mercado inmobiliario que sigue el radar. Puedes cambiarlos, agregar otros o pausarlos.
- **[Recopilación de videos](coleta/)**: hace una lista de los videos del período y descarga los subtítulos. Si un video no tiene subtítulos, lo transcribe con otro programa del INEMA que se instala por separado.
- **[Reglas del guion (en portugués)](auto/roteiro.md)**: le indican a la IA cómo escribir el video corto y el largo: explicar cada tema, citar la fuente y evitar promesas de ganancias.
- **[Ejecución automática](auto/rodar.sh)**: ejecuta las etapas en orden: recopilación, guion, verificación y montaje del video. En modo de prueba se detiene en el guion y no publica.
- **[Verificación de fragmentos](auto/checar.py)**: busca cada fragmento citado en la transcripción e indica cuáles no encontró. La revisión se limita a comprobar si el fragmento aparece, sin evaluar si el guion lo resume bien.
- **[Montaje del video](motor/)**: crea las escenas y las une con el presentador digital. Requiere una tarjeta gráfica, otros proyectos del INEMA y algunos ajustes.

**Qué incluye**

- **[Manual paso a paso](PLAYBOOK.es.md)**: te guía desde una carpeta vacía hasta el guion diario, con instrucciones listas para pedirle a tu IA que adapte el radar a otro sector.
- **[Elección de la IA](auto/ia.yaml)**: define qué IA escribe cada tipo de guion, Claude o Codex (la IA de ChatGPT), y cuánto tiempo puede tardar.
- **[Historial de ediciones](auto/usados.py)**: registra los videos citados en las ediciones guardadas para evitar que se repitan en el resumen diario.
- **[Horarios y publicación](systemd/)**: programan la ejecución para las 7 de la mañana y entregan el video listo. La subida a YouTube está configurada para el INEMA y requiere ajustes para usarla en otro canal.
- **[Edición de ejemplo](edicoes/referencia/)**: le muestra a la IA el formato del guion y de la tabla de datos, con un ejemplo del sector financiero.
- **[Investigación de canales y pruebas (en portugués)](pesquisa/influenciadores.md)**: muestran por qué se incluyó o se quitó cada canal y comprueban, con diez pruebas, que el programa guarda el guion.

---

## El proceso, de principio a fin

1. 🧠 **Fuentes:** Nei aprueba los canales de `canais.json` (validación en [`pesquisa/influenciadores.md`](pesquisa/influenciadores.md)).
2. ⚙️ **Programación:** a las 07:00, `systemd/imobviral-{diario,semanal,domingo}.timer` ejecuta `auto/rodar.sh <modo>`.
3. ⚙️ **Recopilación:** `coleta/listar.py` enumera los videos del período. `coleta/transcrever.sh` obtiene los subtítulos de YouTube y, si no están disponibles, usa Whisper de forma local.
4. 🤖 **Guion:** `auto/roteiro_ia.py` (por suscripción, con el motor configurado en `auto/ia.yaml`) escribe `base.md`, `roteiro.json` y `legenda.txt`.
5. ⚙️ **Verificación:** `auto/checar.py` busca en la transcripción cada fragmento de `base.md`. Si la verificación falla dos veces, el video no sale. El script no compara lo que se dijo en su totalidad con el fragmento: esa revisión depende de la regla del guion y de quien ve el video.
6. ⚙️ **Avatar y video:** el avatar se crea con `motor/avatar_heygen.sh` (estudio de HeyGen, por suscripción) y el video se genera cuadro por cuadro (`motor/gerar_cena.py`, `motor/compor_avatar.sh`).
7. ⚙️ **Entrega:** `auto/publicar.sh` deja el video pendiente. El Radar Viral lo pasa a la cola de `yt-pub-x3` (la revisa cada 5 min), y `yt-pub-x3` lo publica en el próximo horario del canal INEMA TDS (07, 10, 12, 16 o 20 h).
8. 🤖 **Sábado y domingo:** además del video corto, sale uno largo en formato 16:9 (`auto/roteiro-longo.md` y `auto/longo.sh`).

```bash
auto/rodar.sh semanal                                         # ejecución completa (publica)
VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal                   # solo para el bot, sin YouTube
VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal      # se detiene después de generar el guion
REUSAR_ROTEIRO=1 VALIDAR=1 SEM_LONGO=1 auto/rodar.sh semanal  # continúa a partir del guion ya listo
touch edicoes/<edição>/SEGURAR                                # retiene la publicación de una edición
```

## Instalación técnica

Se probó en Linux el 12/12/2026. El programa usa otros proyectos públicos de INEMA, todos en `~/projetos/`.

| Para qué | Qué necesitas |
|---|---|
| Recopilación | `yt-dlp`, `ffmpeg`, `python3` |
| Transcripción sin subtítulos | [inemavox](https://github.com/inematds/inemavox) (Whisper local, GPU) |
| Guion | `claude` o `codex` con la sesión iniciada en una cuenta con suscripción (`auto/ia.yaml`) |
| Generación del video | Node + Playwright/Chromium en `motor/` |
| Avatar y video largo | [explicavideos](https://github.com/inematds/explicavideos), con la sesión iniciada en el perfil de HeyGen y la pantalla virtual `:99` |
| Versión con foto | [cardshorts](https://github.com/inematds/cardshorts) (voz local y música de fondo) |
| Aviso en Telegram | [refazvideo](https://github.com/inematds/refazvideo) |
| Publicación | [yt-pubx](https://github.com/inematds/yt-pubx). La cola `yt-pub-x3` y `radar-viral` están en la computadora de INEMA |

```bash
cd ~/projetos && git clone https://github.com/inematds/imobviral
cd imobviral/motor && npm install playwright && npx playwright install chromium && cd ..
SEM_BOT=1 VALIDAR=1 SEM_LONGO=1 SO_ROTEIRO=1 auto/rodar.sh semanal   # prueba: solo el guion, sin avatar ni envío
tail -f edicoes/$(date +%F)-semanal-validacao/rodada.log
# programación a las 07:00 (solo después de aprobar la prueba)
cp systemd/imobviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now imobviral-diario.timer imobviral-semanal.timer imobviral-domingo.timer
```

Para adaptarlo a otro tema, cambia `canais.json`, el público y las reglas en `auto/roteiro.md` y `auto/roteiro-longo.md`, y el aviso obligatorio en `auto/checar.py`.

## Reglas

- Solo se incluyen hechos o cifras que aparecen en la transcripción, siempre indicando quién los mencionó.
- No se prometen ganancias ni se garantiza que los inmuebles suban de valor. Queda fuera la publicidad de cursos, mentorías, CRM o inmuebles.
- Todos los videos incluyen el aviso «No es una recomendación de inversión ni asesoría legal».

Licencia MIT. El contenido citado pertenece a los canales de origen, que reciben crédito en pantalla. Los canales no patrocinan ni aprueban el proyecto.
