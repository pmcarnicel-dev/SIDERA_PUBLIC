---
name: capturar-fuente
description: >
  Convierte material no textual (vídeos, audios, enlaces web, PDFs o documentos ofimáticos)
  en archivos Markdown (.md) limpios y trazables listos para `raw/AAAA/MM/` y `wiki-forge`,
  aplicando orden estricto de eficiencia y privacidad (subtítulos directos → transcripción
  local con Whisper/ffmpeg → conversión determinista de documentos). Activar siempre que
  entre audio, vídeo, PDF, Word, Excel o contenido web para incorporar al sistema.
---

# Capturar Fuente — Conversión inteligente hacia `raw/`

Esta skill actúa como antesala de `wiki-forge`. Garantiza que SIDERA trabaje siempre sobre texto ligero en `.md`, sin inflar el repositorio con archivos binarios pesados y respetando la privacidad del usuario.

---

## Paso 1 — Filtro de valor (anti-basura)
Antes de guardar nada en `raw/`:
- **Si la fuente aporta conocimiento, contexto, decisiones o referencia duradera:** sigue el flujo completo para archivar el `.md` en `raw/AAAA/MM/`.
- **Si es una consulta efímera sin valor futuro:** conviértela en la carpeta temporal del sistema operativo (fuera del repositorio) para responder al usuario y **no ensucies `raw/`**.

---

## Paso 2 — Comprobar privacidad y almacén externo
1. Consulta `wiki/entorno-y-formatos.md` para conocer dónde aloja el usuario los binarios pesados (`Google Drive`, `OneDrive`, varias rutas según ámbito o carpeta local).
2. Comprueba si el archivo contiene **datos sensibles o confidenciales** (DNI, salud, cuentas, contratos de terceros, reuniones privadas). Si el procesamiento requiriera enviarlo a un servicio web público o externo no autorizado, **detente, avisa y pregunta al usuario** antes de proceder, priorizando siempre herramientas locales.

---

## Paso 3 — Orden estricto de conversión según tipo de fuente

### A. Vídeo o audio (online o local)
Sigue este orden exacto para ahorrar tiempo, cuota y proteger la privacidad:
1. **Subtítulos directos primero (fuentes online):** Si es un vídeo online (p. ej. YouTube) que ya dispone de subtítulos, extráelos directamente (p. ej. con `yt-dlp` o herramienta de extracción). Tarda segundos y evita procesamiento pesado.
2. **Transcripción local (`Whisper` / `ffmpeg`):** Si no existen subtítulos o se trata de un archivo local/reunión privada, extrae/prepara el audio con `ffmpeg` y transcríbelo en local con `faster-whisper` / `whisper` (sin subir archivos privados a terceros).
3. **Limpieza sin alterar hechos:** Conserva hablantes y marcas de tiempo si existen; elimina únicamente ruido técnico de formato sin inventar ni omitir afirmaciones.

### B. PDFs, Word, PowerPoint, hojas de cálculo y webs
- Usa conversores deterministas (`markitdown`, `pandoc` o scripts `Python` dedicados) para extraer texto y tablas a Markdown limpio preservando la estructura original.
- Para tablas numéricas complejas, preserva el archivo tabular o referencia exacta para poder calcular después con `Python`/`SQL` (nunca a ojo).

---

## Paso 4 — Archivar en `raw/AAAA/MM/` y enlazar binario pesado
1. Verifica la **fecha real del sistema** (o la fecha del documento/reunión si aplica).
2. Si existe un archivo binario pesado original (`.mp4`, `.mp3`, PDF grande), indícale o muévelo al almacén externo configurado en `wiki/entorno-y-formatos.md` (nunca lo guardes dentro del repositorio `GitHub`).
3. Guarda el texto resultante en `raw/AAAA/MM/AAAA-MM-DD-nombre-kebab-case.md` con cabecera informativa mínima:

```markdown
---
fuente_original: "<URL o ruta exacta en el almacén externo>"
tipo_origen: video | audio | reunion | pdf | documento | web | nota
fecha_fuente: YYYY-MM-DD
metodo_captura: subtitulos | whisper-local | conversion-determinista | texto-directo
---

# Título de la fuente

[Contenido íntegro extraído...]
```

4. Recuerda que una vez archivado en `raw/`, el archivo es **inmutable**.
5. Si procede incorporar su conocimiento a la red, invoca a continuación `skills/wiki-forge/SKILL.md` (si es un lote grande de muchas fuentes, delega en `agentes/investigador-pesado.md`).
