# Esquema de estado y validación para `security-audit`

> Recurso de Capa 3 (se carga únicamente durante las Fases 1 y 4 de `skills/security-audit/SKILL.md`).

## 1. `.security-audit/coverage-ledger.json`
Permite que las siguientes auditorías sean incrementales (revisando solo archivos nuevos o modificados desde `ultimo_commit_auditado`).

```json
{
  "fecha_auditoria": "YYYY-MM-DD",
  "ultimo_commit_auditado": "<hash-git-o-inicial>",
  "unidades": [
    {
      "id": "mod-auth",
      "archivos": ["src/auth/login.ts", "src/middleware.ts"],
      "estado": "auditado | pendiente | modificado",
      "ultima_revision": "YYYY-MM-DD"
    }
  ]
}
```

## 2. `.security-audit/findings.json`
Cada hallazgo registrado tras la Fase 3 (Hunter vs. Disprover) debe cumplir exactamente estas claves obligatorias:

```json
{
  "fecha": "YYYY-MM-DD",
  "hallazgos": [
    {
      "id": "SEC-001",
      "titulo": "Resumen claro en una línea",
      "severidad": "critica | alta | media | baja",
      "estado": "confirmado | requiere_validacion | descartado",
      "archivo": "ruta/al/archivo.ext",
      "lineas": "12-28",
      "evidencia": "Fragmento o explicación concreta verificada en código",
      "veredicto_disprover": "Por qué se confirma, qué falta verificar o por qué se descarta",
      "remediacion": "Cambio concreto recomendado para cerrarlo"
    }
  ]
}
```

## 3. Reglas del script validador determinista (Fase 4)
Antes de emitir `REPORT.md`, un script breve verifica automáticamente:
1. Que `findings.json` es JSON válido y contiene los 9 campos obligatorios por hallazgo.
2. Que `severidad` pertenece a `{critica, alta, media, baja}` y `estado` a `{confirmado, requiere_validacion, descartado}`.
3. Que todos los `id` son únicos y todas las rutas en `archivo` existen realmente en el proyecto.
4. Que el conteo por severidad en `REPORT.md` coincide matemáticamente con `findings.json`.
