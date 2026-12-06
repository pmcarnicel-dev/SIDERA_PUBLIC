---
name: security-audit
description: >
  Auditoría profunda e incremental de ciberseguridad en 6 fases (basada en
  `cloudflare/security-audit-skill`) más comprobación funcional básica antes de publicar
  o actualizar aplicaciones web, APIs o código. Estrictamente de solo lectura: mapea
  fronteras de confianza, registra cobertura incremental, separa mediante subagentes
  al cazador de vulnerabilidades del verificador adversario y ordena hallazgos por
  severidad. Activar obligatoriamente antes de desplegar o actualizar una app/web.
---

# Security Audit — Auditoría incremental en 6 fases y QA pre-despliegue

Inspirada en el flujo multi-fase de `cloudflare/security-audit-skill` y adaptada a la arquitectura agnóstica de SIDERA (válida para `Cloudflare`, `Supabase`, `Vercel`, `GitHub` o cualquier backend/frontend).

> **Regla inviolable:** Esta auditoría es estrictamente de **solo lectura y análisis estático/local controlado**. Prohibido lanzar ataques destructivos o pruebas de intrusión sobre servicios en producción no autorizados.

Para el formato exacto de los archivos de estado y esquema de validación de hallazgos, consulta `references/esquema-hallazgos.md` solo al iniciar la Fase 1 y la Fase 4.

---

## Flujo en 6 fases (con modo incremental)

### Fase 1 — Reconocimiento y cobertura (solo lectura)
1. Comprueba si ya existe un registro previo `.security-audit/coverage-ledger.json` en el subproyecto:
   - **Primera auditoría:** mapea arquitectura completa, puntos de entrada (rutas, endpoints, formularios, webhooks), fronteras de confianza, gestión de secretos/variables de entorno y acceso a datos (incluidas políticas `RLS` si usa `Supabase`). Genera `.security-audit/architecture.md` y `.security-audit/coverage-ledger.json`.
   - **Actualización posterior (modo incremental):** compara con el último commit auditado en `GitHub` y marca para revisión **únicamente los archivos nuevos o modificados** y sus dependencias directas.

### Fase 2 — Caza guiada por cobertura (*Hunter*)
- Divide las unidades pendientes del `coverage-ledger.json` y delega en **`agentes/ejecutor-paralelo.md`** (en modo estrictamente de solo lectura) la búsqueda sistemática de vulnerabilidades:
  - Claves API, tokens o credenciales expuestas en código cliente o repositorio.
  - Rutas, paneles de administración o endpoints sin autenticación/autorización.
  - Tablas o almacenamiento con permisos excesivos o sin políticas de acceso (`RLS` en `Supabase`, buckets públicos).
  - Inyecciones (SQL, XSS, comandos, *prompt injection* en agentes hacia terceros), validaciones faltantes y exposición de datos personales/RGPD.
- Cada candidato debe aportar archivo, líneas exactas, escenario de explotación plausible y severidad preliminar (`critica | alta | media | baja`).

### Fase 3 — Verificación adversaria independiente (*Disprover*)
- **Separación estricta de funciones:** el subagente que encontró un candidato **nunca** lo da por confirmado.
- Envía cada candidato a **`agentes/arbitro-critico.md` (en frío, solo lectura)** con una misión única: **intentar refutarlo / demostrar si es un falso positivo** revisando el código real, middlewares y defensas existentes.
- Clasifica cada candidato exactamente en uno de tres estados: `confirmado`, `requiere_validacion` o `descartado`.

### Fase 4 — Registro estructurado y validación determinista
- Guarda todos los hallazgos en `.security-audit/findings.json` siguiendo el esquema de `references/esquema-hallazgos.md`.
- Ejecuta una verificación determinista (script `Python`/`Node` rápido) que compruebe integridad de campos obligatorios, severidades válidas, rutas existentes y cero duplicados (nunca valides la tabla «a ojo»).

### Fase 5 — Comprobación funcional básica («rompe-webs» / no regresión)
Antes de dar luz verde al despliegue, verifica (manual o asistido, sin alterar datos reales de producción) que:
- Lo que ya funcionaba antes de los cambios sigue operando sin regresión.
- Los flujos clave soportan casos borde básicos: campos vacíos, valores negativos o caracteres especiales, recarga de página y vista móvil.

### Fase 6 — Informe accionable y compuerta de despliegue
- Genera `.security-audit/REPORT.md` separando claramente:
  1. **Bloqueantes (`critica` / `alta` confirmadas):** deben corregirse antes de publicar.
  2. **Recomendaciones (`media` / `baja`)** y **Elementos en `requiere_validacion`**.
  3. **Estado de cobertura** actualizado en `.security-audit/coverage-ledger.json` y resultado de QA funcional.
- **Compuerta final (Semáforo Nivel 2):** nunca publiques ni despliegues automáticamente; entrega el informe al usuario y espera confirmación expresa (corrigiendo primero los bloqueantes si los hubiera).
