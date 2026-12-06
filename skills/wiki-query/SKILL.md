---
name: wiki-query
description: >
  Consulta la base de conocimiento `wiki/` con coste mínimo entrando obligatoriamente por
  `wiki/index.md`, abriendo solo las páginas relevantes y aplicando los 4 gatillos
  obligatorios de bajada a los originales inmutables en `raw/`. Activar ante cualquier
  pregunta sobre contexto del usuario, personas, proyectos, decisiones, reglas o historial
  compilado en la wiki.
---

# Wiki-Query — Búsqueda quirúrgica y verificación en `raw/`

Tu misión es responder con exactitud y mínimo consumo de contexto, sin leer la wiki entera a ciegas pero sin caer jamás en imprecisiones por exceso de resumen.

---

## Flujo obligatorio de consulta

### Paso 1 — Entrar siempre por `wiki/index.md`
- Lee `wiki/index.md` (catálogo de una línea por página).
- **Prohibido** recorrer toda la carpeta `wiki/` o leer decenas de archivos «por si acaso».
- Selecciona únicamente las **1–3 páginas** directamente pertinentes a la pregunta.

### Paso 2 — Leer los nodos relevantes y verificar vigencia
- Abre las páginas seleccionadas y comprueba su cabecera (`tipo`, `estado`, `fecha_actualizacion`).
- Prioriza siempre el bloque `## Estado vigente`; no confundas nunca un registro `historico` o `reemplazada` con el estado actual.
- Si una página enlaza vía `[[wikilink]]` a otra pieza clave para completar la respuesta, ábrela sin caer en cadenas largas innecesarias.

### Paso 3 — Los 4 gatillos obligatorios de bajada a `raw/`
Un resumen en `wiki/` puede omitir letra pequeña. **Baja obligatoriamente al archivo original en `raw/AAAA/MM/`** (siguiendo el enlace en `fuentes:` o la página puente en `wiki/fuentes/`) siempre que se dé **cualquiera** de estos 4 supuestos:
1. **Cita literal o atribución exacta:** el usuario pide qué se dijo palabra por palabra o quién afirmó algo concreto.
2. **Cifras, fechas límite, cláusulas o datos críticos:** presupuestos, importes, condiciones legales/técnicas o especificaciones donde un error de redondeo o matiz tendría impacto.
3. **Contradicción o duda:** dos páginas de `wiki/` chocan entre sí o un dato vigente parece ambiguo.
4. **Falta de profundidad:** la ficha de `wiki/` menciona el tema pero no contiene el detalle necesario para ejecutar bien el encargo actual.

*(Si además existen datos estructurados verificables —tablas, facturas, bases de datos— que contradigan una transcripción o correo en `raw/`, prevalece siempre el dato verificable señalando explícitamente la discrepancia).*

### Paso 4 — Responder con trazabilidad
- Responde de forma directa y clara.
- Cierra citando exactamente de dónde sale la información:
  > Fuentes: `[[pagina-wiki-1]]`, `[[pagina-wiki-2]]` *(y archivo de `raw/` si se verificó en fuente original)*.
- **Nunca inventes** lo que no conste en `wiki/` ni en `raw/`: indica el vacío con claridad y pregunta si el usuario desea aportar o capturar una fuente nueva.
