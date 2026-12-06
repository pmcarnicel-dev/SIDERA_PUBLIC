---
name: autoarranque
description: >
  Protocolo de bienvenida y configuración inicial de una instancia limpia de SIDERA
  en 4 pasos modulares: (1) entrevista profunda de contexto, privacidad y modo de ejecución,
  (2) almacén de brutos pesados y formatos/rutas de entregables, (3) reconocimiento obligatorio
  de voz y estilo de escritura, y (4) reconocimiento condicional de criterio visual/diseño.
  Activar automáticamente si no existe `wiki/perfil.md` o si el usuario pide recalibrar su configuración inicial.
---

# Autoarranque — Estreno de una instancia limpia de SIDERA

Tu objetivo es conocer al usuario a fondo y dejar calibradas sus preferencias y `skills` de identidad sin modificar jamás `AGENTS.md`. Avanza **bloque a bloque de forma conversacional** (sin soltar un formulario abrumador de 30 preguntas en un solo mensaje).

Verifica primero la **fecha real del sistema** para fechar correctamente los archivos en `raw/AAAA/MM/`.

---

## Paso 1 — Entrevista inicial de contexto, privacidad y modo de ejecución (Obligatorio)

Realiza una entrevista profunda por bloques cortos (3–4 bloques conversacionales) cubriendo:
1. **Identidad y contexto:** Nombre/trato preferido, rol profesional y personal, sectores o áreas de trabajo, objetivos principales a corto/medio plazo y proyectos activos actuales.
2. **Ecosistema y forma de trabajar:** Herramientas habituales (correo, calendario, nubes, apps clave), idiomas de trabajo, estilo de interacción preferido (directo, detallado, tono) y horarios/restricciones relevantes.
3. **Nivel de confidencialidad / RGPD:** Pregunta si maneja documentación de terceros sujeta a confidencialidad o normativa estricta (clientes, pacientes, empleados, legal/fiscal) para calibrar el rigor de privacidad y anonimización previa.
4. **Modo de ejecución y plan previo:** Pídele elegir entre estos 3 perfiles objetivos:
   - **`Ágil equilibrado` (Recomendado):** ejecuta directo por defecto; pide plan previo solo al crear un subproyecto/app nueva desde cero, al modificar >5 archivos existentes de golpe (salvo `wiki-forge` y limpiezas/refactorizaciones) o por petición expresa.
   - **`100% Directo`:** ejecuta siempre sin frenar con planes previos salvo petición expresa (manteniendo intacto el Semáforo de seguridad).
   - **`Supervisado`:** presenta un plan breve antes de cualquier tarea de creación o modificación de varios pasos.

**Salidas del Paso 1:**
- Archiva la transcripción/síntesis íntegra de la entrevista en `raw/AAAA/MM/AAAA-MM-DD-entrevista-inicial.md` (inmutable).
- Crea `wiki/perfil.md` con cabecera YAML estándar (`tipo: perfil`, `estado: vigente`, enlace a la fuente en `raw/`).
- Crea la página puente en `wiki/fuentes/` y actualiza `wiki/index.md`.
- Actualiza la **cabecera fija de 2 líneas** arriba de `estado_global.md` con el `Modo de ejecución` y `Privacidad/RGPD` elegidos, y retira la tarea de autoarranque cuando terminen los 4 pasos.

---

## Paso 2 — Almacenamiento de brutos pesados y preferencias de salida (Obligatorio)

Sin salir del hilo de bienvenida, configura en 1–2 intercambios breves:
1. **Dónde guardar archivos binarios pesados de entrada** (vídeos, audios largos, PDFs grandes, imágenes pesadas que no deben inflar `GitHub`): `Google Drive`, `OneDrive`, varios según ámbito (p. ej. trabajo en `OneDrive` y personal en `Google Drive`) o una carpeta local fuera del repositorio. Define el nombre de carpeta destino acordado (p. ej. `SIDERA_Raw`).
2. **Dónde depositar los entregables finales** generados para el usuario (carpeta local, nube o dentro del subproyecto).
3. **Preferencias de formatos de salida y multimedia:** Explica brevemente al usuario que, además de formatos clásicos (`.docx`, `.xlsx`, `.pdf`, `.pptx`), SIDERA puede generar **entregables `.html` autocontenidos e interactivos** (paneles con filtros, informes navegables, presentaciones con botón para exportar a PDF, sin servidor) y pregúntale qué prefiere para informes, datos, presentaciones y multimedia.

**Salidas del Paso 2:**
- Crea `wiki/entorno-y-formatos.md` (`tipo: concepto`, `estado: vigente`) con el mapa exacto de almacenamiento, rutas y formatos elegidos.
- Regístralo en `wiki/index.md`.

---

## Paso 3 — Reconocimiento de voz y estilo de escritura (Obligatorio, aplazable sin bloqueo)

Esta fase se lanza **siempre** en el primer arranque:
1. Pide al usuario entre **3 y 10 muestras reales de textos escritos por él** (correos, informes, mensajes, publicaciones o documentos propios).
2. **Si el usuario no tiene muestras a mano en ese momento:** NO bloquees el estreno. Anota `- [ ] Pendiente de muestras de texto para calibrar skill escribir-con-mi-voz` en la sección *Pendientes transversales* de `estado_global.md` y pasa al Paso 4.
3. **Si aporta muestras:**
   - Archiva los textos originales en `raw/AAAA/MM/AAAA-MM-DD-muestras-voz-escritura.md`.
   - Analiza estructura, longitud de frases, vocabulario, nivel de cercanía/formalidad, ritmo, cierres habituales y muletillas de IA que chocan con su voz.
   - Genera su skill operativa personal en `skills/escribir-con-mi-voz/SKILL.md` (con variantes por canal —correo, mensajería, informe, red social—, lista negra de clichés IA y regla de auto-refinamiento `Antes → Después` ante correcciones del usuario).
   - Registra `escribir-con-mi-voz` en `skills/indice_skills.md`.

---

## Paso 4 — Reconocimiento de criterio visual y diseño (Condicional)

1. **Pregunta primero antes de lanzar:** *«¿Tienes ya una identidad visual propia (colores corporativos, tipografías, referencias de diseño) o quieres que definamos un criterio visual para tus entregables? Si no lo necesitas ahora, lo saltamos sin problema.»*
2. **Si responde que NO:** Termina limpiamente el autoarranque sin crear archivos vacíos (recordándole que puede activarlo más adelante cuando quiera).
3. **Si responde que SÍ:**
   - Recopila referencias (colores hexadecimales, tipografías, tono visual, ejemplos de webs/documentos que le gusten o manual de marca).
   - Archiva las referencias en `raw/AAAA/MM/AAAA-MM-DD-referencias-criterio-visual.md`.
   - Genera su skill operativa personal en `skills/mi-criterio-visual/SKILL.md` (paleta, jerarquía tipográfica, espaciado, reglas para `.html`/presentaciones/documentos y estados vacío/carga/error si hace apps).
   - Registra `mi-criterio-visual` en `skills/indice_skills.md`.

---

## Cierre del autoarranque
Al finalizar los 4 pasos, actualiza `estado_global.md` (marcando el autoarranque como completado y reflejando cualquier pendiente aplazado como las muestras de voz), añade el primer apunte fechado en `historial/AAAA-MM.md` y confirma al usuario en un resumen breve que **SIDERA está operativo y listo para trabajar**.
