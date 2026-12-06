---
name: wiki-forge
description: >
  Construye, actualiza y audita la red de conocimiento en `wiki/` a partir de fuentes
  inmutables de `raw/` y decisiones duraderas de las sesiones. Aplica ontología operativa
  con cabecera YAML cerrada, control de vigencia (dato actual vs. histórico), enlaces
  semánticos útiles sin cuotas artificiales y auditoría `lint` (cero enlaces rotos y
  cero páginas huérfanas). Activar al ingestar fuentes, cristalizar aprendizajes en `wiki/`
  o revisar la salud de la base de conocimiento.
---

# Wiki-Forge — Compilación y mantenimiento de la ontología operativa

El conocimiento en SIDERA se compila una vez y se acumula: `raw/` guarda los originales inmutables; `wiki/` guarda páginas vivas, claras e interconectadas.

---

## Operaciones

### 1. `INGEST` — Incorporar una fuente de `raw/` o cristalizar una decisión
1. **Leer completo** el archivo de `raw/AAAA/MM/...` (sin modificarlo jamás) y revisar `wiki/index.md` para conocer qué páginas existen ya y evitar duplicados.
2. **Crear la página puente en `wiki/fuentes/`:** Un resumen fiel de la fuente con `tipo: fuente`, fecha y enlace directo al archivo original en `raw/` (`[[AAAA-MM-DD-nombre-fuente]]` o ruta exacta).
3. **Extraer entidades reales del contenido** según los tipos cerrados de la ontología:
   `perfil | persona | organizacion | proyecto | concepto | herramienta | decision | fuente`
4. **Crear o actualizar páginas temáticas** en `wiki/` (subcarpetas limpias por dominio si el volumen lo justifica):
   - **Si la página ya existe:** amplíala; **nunca la dupliques**.
   - **Control de vigencia obligatorio:** si una fuente nueva cambia una cifra, fecha, responsable o decisión anterior, actualiza el bloque `## Estado vigente` arriba y registra el dato anterior fechado en `## Historial de cambios` abajo (sin mezclar lo caducado con lo vigente). Si una decisión entera queda sustituida, cambia su frontmatter a `estado: reemplazada` y enlaza la nueva decisión.
   - **Puentes operativos:** cuando una página de `wiki/` corresponda a un subproyecto activo o a un procedimiento automatizado, enlaza explícitamente su `proyectos/<nombre>/relevo.md` o la `skill` en `skills/<nombre>/SKILL.md`.
5. **Enlazar con criterio semántico (sin cuotas artificiales):**
   - Convierte en `[[wikilink]]` toda mención relevante a una entidad que tenga página propia, pero **nunca inflando enlaces triviales** para cumplir cuotas numéricas artificiales.
   - En la sección `## Relaciones`, expresa el rol real de la relación (`responsable:`, `depende_de:`, `afecta_a:`, `subproyecto:`, `skill_asociada:`, `origen:`).
6. **Actualizar `wiki/index.md`** manteniendo exactamente una línea clara por página (enlace + resumen breve).

### 2. `LINT` — Auditoría técnica obligatoria (tras lotes o bajo demanda)
Revisa toda `wiki/` y reporta resultados con números exactos antes de corregir:
1. **Cabecera YAML (100%):** Todas las páginas usan exactamente los campos estándar y valores válidos de `tipo` y `estado`.
2. **Idioma coherente:** Sin mezcla accidental de inglés/español (respetando nombres propios de herramientas).
3. **Cero enlaces fantasma:** Ningún `[[wikilink]]` apunta a una página inexistente.
4. **Cero huérfanas:** Todas las páginas de `wiki/` figuran en `wiki/index.md` y tienen al menos una conexión legítima.
5. **Cobertura de `raw/`:** Todos los archivos de `raw/AAAA/MM/` están referenciados desde al menos una página en `wiki/fuentes/`.
6. **Vigencia limpia:** Sin contradicciones sin resolver entre páginas activas.

---

## Plantilla obligatoria de página `wiki/`

Nombres de archivo en `kebab-case` sin tildes ni caracteres especiales (`proyecto-web.md`). Longitud recomendada: 150–450 palabras (dividir si crece demasiado).

```markdown
---
tipo: perfil | persona | organizacion | proyecto | concepto | herramienta | decision | fuente
estado: activo | vigente | pausado | historico | reemplazada
tags: [dominio, subtema]
fuentes: ["raw/AAAA/MM/AAAA-MM-DD-nombre-fuente.md"]
fecha_creacion: YYYY-MM-DD
fecha_actualizacion: YYYY-MM-DD
---

# Título claro

## Estado vigente
Síntesis directa del estado actual, hechos confirmados y evidencia concreta con [[wikilinks]] naturales.

## Detalle y evidencia
Contexto, datos clave, citas o referencias verificables.

## Relaciones
- Responsable / Participa: [[...]]
- Depende de / Afecta a: [[...]]
- Operación asociada: `proyectos/<nombre>/relevo.md` o `skills/<nombre>/SKILL.md` (si aplica)

## Historial de cambios
- `YYYY-MM-DD`: Dato anterior o evolución relevante (Fuente: [[fuente-origen]]).
```

---

## Reglas al delegar lotes masivos a subagentes
Si hay muchas fuentes nuevas en `raw/entrada/` o `raw/AAAA/MM/` y delegas en `agentes/investigador-pesado.md` o `agentes/ejecutor-paralelo.md`, incluye **obligatoriamente** en el encargo:
1. **Idioma estricto** de las páginas.
2. **La plantilla YAML exacta** de arriba (prohibido inventar campos como `title`, `created` o `category`).
3. **El contenido completo de `wiki/index.md`** para enlazar solo a páginas reales y no duplicar entidades.
4. Al terminar el lote, ejecuta siempre un `LINT` completo antes de cerrar.
