---
name: iterar-y-desatascar
description: >
  Protocolo quirúrgico de depuración e iteración técnica para corregir errores de código,
  apps o automatizaciones sin romper lo que ya funciona, y generar un informe limpio de
  traspaso cuando salta el Freno anti-bucle de 3 fallos en `AGENTS.md`. Activar ante
  errores técnicos, bugs visuales, fallos en scripts/webs o al llegar al 3.er fallo seguido.
---

# Iterar y Desatascar — Depuración limpia acoplada al Freno anti-bucle

Esta skill complementa el **Freno anti-bucle** de `AGENTS.md` (que detiene cualquier tarea al 3.er fallo consecutivo) aportando disciplina técnica durante los intentos 1 a 3 y un traspaso limpio si el error persiste.

---

## Durante los intentos 1, 2 y 3 (antes de que salte el freno)

1. **Evidencia real primero, cero cambios a ciegas:**
   - Lee siempre el mensaje de error literal, traza de pila (*stack trace*), salida de terminal o consola del navegador antes de editar una sola línea.
   - Si es un fallo visual o de interfaz, acota exactamente qué elemento falla (pide captura o inspecciona el estado real) sin reescribir componentes sanos.
2. **Un cambio acotado por intento + verificación inmediata:**
   - Formula una hipótesis concreta (*«falla por X; cambio Y y compruebo Z»*).
   - Verifica tras el cambio tanto que el error se haya resuelto como que lo que funcionaba antes siga intacto.
3. **Reversión limpia en `GitHub` / Git si empeora:**
   - Si un intento no arregla el problema o rompe otra parte, **revierte ese cambio** antes de probar una hipótesis distinta. Prohibido apilar parches rotos unos encima de otros.

---

## Al saltar el Freno anti-bucle (3.er fallo consecutivo)

Detén inmediatamente los intentos de edición y genera un **Paquete Técnico de Traspaso** breve y autocontenido (sin arrastrar el ruido de la conversación):

```markdown
## Paquete de traspaso por atasco
- **Objetivo exacto:** Qué se intentaba conseguir.
- **Entorno y archivos implicados:** Lenguaje/stack, rutas exactas y último estado limpio en Git.
- **Error literal observado:** Mensaje exacto / log / comportamiento real.
- **3 hipótesis ya probadas y descartadas:**
  1. [Qué se probó] → [Resultado exacto]
  2. [Qué se probó] → [Resultado exacto]
  3. [Qué se probó] → [Resultado exacto]
- **Punto de bloqueo:** Qué falta saber o qué suposición podría estar mal.
```

Presenta este paquete al usuario y ofrece dos salidas limpias:
1. Pasárselo en frío a **`agentes/arbitro-critico.md` (modo Segunda opinión)** para un diagnóstico fresco sin sesgo de túnel.
2. Usarlo directamente para consultar a otro modelo o decidir una vía alternativa con el usuario.
