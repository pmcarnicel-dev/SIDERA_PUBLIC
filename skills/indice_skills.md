# Índice de Skills (`skills/indice_skills.md`)

> Catálogo ligero de «lomos» para descubrimiento rápido en cualquier proveedor o conector de IA sin recorrer carpetas ni modificar `AGENTS.md`. Lee el archivo `SKILL.md` completo únicamente cuando la tarea encaje con su descripción.

## Skills universales de fábrica (`SIDERA`)

| Skill | Ruta | Cuándo activarla |
|---|---|---|
| `autoarranque` | `skills/autoarranque/SKILL.md` | Al estrenar una instancia limpia sin `wiki/perfil.md` o cuando el usuario pida recalibrar su configuración inicial (perfil, almacenamiento/formatos, voz o diseño). |
| `capturar-fuente` | `skills/capturar-fuente/SKILL.md` | Al recibir vídeos, audios, enlaces, PDFs o documentos ofimáticos que deban convertirse a `.md` limpio (priorizando subtítulos → Whisper local → conversores deterministas) antes de archivar en `raw/`. |
| `wiki-forge` | `skills/wiki-forge/SKILL.md` | Al ingestar fuentes nuevas desde `raw/`, actualizar páginas de `wiki/`, mantener la ontología YAML/vigencia o pasar auditoría `lint` (cero huérfanas y cero enlaces rotos). |
| `wiki-query` | `skills/wiki-query/SKILL.md` | Al consultar conocimiento, contexto, decisiones o histórico del usuario entrando por `wiki/index.md` y bajando a `raw/` cuando se requiera precisión literal o cifras exactas. |
| `arquitecto-proyecto` | `skills/arquitecto-proyecto/SKILL.md` | Al inaugurar desde cero un subproyecto multisesión (`proyectos/<nombre>/`), una aplicación o una automatización nueva para fijar el diseño en 1 página antes de construir. |
| `gestor-skills` | `skills/gestor-skills/SKILL.md` | Al crear una `skill` nueva (desde ejemplos, correcciones o vídeo), revisar seguridad de una `skill` externa de terceros, evitar solapamientos o auditar/podar el catálogo. |
| `modo-tutor` | `skills/modo-tutor/SKILL.md` | Cuando el usuario pida aprender, comprender el funcionamiento interno de algo o recibir una explicación profunda con analogías, pros y contras (evitando resúmenes pasivos). |
| `iterar-y-desatascar` | `skills/iterar-y-desatascar/SKILL.md` | Ante fallos técnicos o de código: leer errores reales antes de editar, revertir en Git si un intento empeora y generar informe limpio de traspaso si salta el freno anti-bucle. |
| `security-audit` | `skills/security-audit/SKILL.md` | Antes de publicar o actualizar una aplicación web o código: auditoría incremental en 6 fases en modo solo lectura (Cazador vs. Verificador adversario) y verificación funcional. |

## Skills propias del usuario
*(Se irán registrando aquí automáticamente al generarse —p. ej. `escribir-con-mi-voz`, `mi-criterio-visual`— o al instalar `skills` de oficio vía `gestor-skills`.)*
