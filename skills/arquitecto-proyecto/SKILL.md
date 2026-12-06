---
name: arquitecto-proyecto
description: >
  Protocolo breve de diseño previo en 1 página antes de construir desde cero un subproyecto
  multisesión (`proyectos/<nombre>/`), una aplicación web o una automatización nueva.
  Alinea las 6 preguntas clave —incluyendo qué NO hará la v1 y cómo probarlo— para evitar
  trabajo desperdiciado. Activar al inaugurar un subproyecto/app nueva o cuando el usuario pida planificar.
---

# Arquitecto de Proyecto — Diseño en 1 página antes de construir

Frena el impulso de escribir código o crear decenas de archivos antes de tener claro el destino. Produce un plano claro de **1 sola página** y espera validación del usuario antes de empezar a construir.

---

## Las 6 preguntas obligatorias del plano

Si ya conoces la respuesta a varias por `wiki/` o el encargo del usuario, rellénalas directamente y pregunta **solo** lo que falte (máximo 3–4 preguntas concisas; pide un ejemplo de referencia si el resultado visual o formato es subjetivo):

1. **Para quién es y qué problema elimina:** Usuario final (uso propio vs. terceros) y fricción concreta que resuelve. *(Si es para terceros —clientes, empleados, visitas web—, marca explícitamente el requisito de entorno estanco `sandbox` sin acceso jamás a `wiki/`, `raw/` ni conectores privados de SIDERA).*
2. **Qué ve y toca el usuario:** Interfaz o entregable (`.html` autocontenido, app web, CLI, automatización en segundo plano) y flujos principales.
3. **Qué guarda y procesa:** Estructura de datos (`.md` locales, tablas en `Supabase` región UE, almacenamiento externo) y nivel de privacidad/RGPD.
4. **Qué conecta:** APIs, MCPs, webhooks o repositorios externos necesarios (siguiendo la prioridad: `wiki/` → Script/API → MCP → Navegador).
5. **Qué NO hará la v1 (frontera anti-desvío):** Lista explícita de funciones tentadoras que se dejan fuera de esta primera versión para entregar rápido y limpio.
6. **Cómo comprobaremos que funciona:** Criterios verificables de éxito y pruebas mínimas antes de darlo por cerrado (recordando el paso por `security-audit` si se publica una app web).

---

## Salida al aprobarse el plano
1. Crea `proyectos/<nombre-kebab>/relevo.md` (máx. 300 palabras) y `proyectos/<nombre-kebab>/historial/`.
2. Añade el subproyecto en 1–2 líneas dentro de `estado_global.md`.
3. Si el proyecto va a evolucionar con código, confirma que trabaja sobre repositorio privado en `GitHub` (y ramas separadas si se delegan subtareas en paralelo).
4. Si el plan tiene riesgos estratégicos o técnicos importantes, ofrece opcionalmente pasarlo en frío por `agentes/arbitro-critico.md` en modo *Premortem* antes de empezar.
