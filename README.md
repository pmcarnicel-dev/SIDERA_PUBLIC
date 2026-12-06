# SIDERA

Plantilla limpia de **SIDERA**: un sistema orquestador de trabajo, memoria persistente y segundo cerebro en Markdown diseñado para funcionar con cualquier proveedor de IA que trabaje sobre carpetas locales o repositorios (`Antigravity`, `Claude Code`, `OpenAI Codex`, `Cursor`, `Gemini CLI`, etc.).

> **Nota:** La IA se rige exclusivamente por `AGENTS.md` (y `CLAUDE.md` como puente de una línea). Este `README.md` es únicamente una guía rápida para personas humanas.

## Cómo estrenar tu propia instancia privada

1. **Crea tu repositorio privado** a partir de esta plantilla (*Use this template* → visibilidad **Private**). Nunca subas tus datos personales al repositorio público.
2. **Clónalo en tu ordenador** y ábrelo con tu agente de IA habitual.
3. **Empieza a hablar:** al detectar que aún no existe `wiki/perfil.md`, SIDERA lanzará automáticamente su protocolo de **primer autoarranque en 4 pasos**:
   - Entrevista inicial de contexto, privacidad y modo de ejecución.
   - Configuración de almacén para archivos brutos pesados (`Google Drive`, `OneDrive`, mixto o local) y preferencias de entregables (incluyendo `.html` interactivo).
   - Reconocimiento de tu voz/estilo de escritura (generando tu propia `skill` operativa).
   - Reconocimiento opcional de tu criterio visual/diseño si deseas definirlo.
4. *(Opcional)* Abre esta misma carpeta como bóveda en **Obsidian** si deseas navegar visualmente tu `wiki/` y su grafo de enlaces.

## Estructura principal

- `AGENTS.md` / `CLAUDE.md`: constitución inmutable del sistema y mapa fijo de carpetas.
- `estado_global.md`: torre de control ligera que SIDERA lee siempre al arrancar.
- `proyectos/`: subproyectos multisesión con su propio `relevo.md` e `historial/`.
- `historial/`: archivo pasivo mensual (`AAAA-MM.md`), coste cero en el arranque.
- `raw/`: fuentes originales inmutables (`entrada/` y archivo ordenado `AAAA/MM/`).
- `wiki/`: red de conocimiento compilada e interconectada (`index.md`, `fuentes/` y nodos tipados).
- `skills/`: 9 capacidades universales de fábrica + las `skills` que vayas creando.
- `agentes/`: 3 arquetipos estables de subagentes (`arbitro-critico`, `investigador-pesado`, `ejecutor-paralelo`).
