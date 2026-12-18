# AGENTS.md

## Política obligatoria de ramas y despliegue

Esta política aplica a Codex y a cualquier agente que trabaje en este repositorio.

### Ramas

- `main`: contiene exclusivamente código estable, probado y listo para producción.
- `develop`: rama de trabajo para desarrollo, mejoras, nuevas funciones, refactorizaciones, correcciones de bugs y pruebas.
- Si `develop` no existe, créala desde el estado actual de `main` antes de iniciar nuevo desarrollo.

### Flujo de trabajo

1. No desarrolles directamente sobre `main`.
2. Implementa, corrige, prueba y realiza commits/push en `develop`.
3. Todo bug detectado durante pruebas debe corregirse primero en `develop` y volver a probarse.
4. Ejecuta las pruebas y regresiones relevantes antes de considerar una versión estable.
5. Mantén en `develop` cualquier cambio incompleto, experimental o pendiente de validación.
6. Después de un conjunto coherente de actualizaciones, pruebas y correcciones, si `develop` está estable, informa:
   - funcionalidades y cambios incluidos;
   - bugs corregidos;
   - pruebas ejecutadas y resultados;
   - riesgos o pendientes conocidos.
7. Luego pregunta explícitamente si se autoriza promover `develop` a `main`.
8. **Nunca hagas merge, push directo ni promociones cambios a `main` sin autorización expresa del usuario.**
9. Tras la autorización, verifica nuevamente el estado y las pruebas críticas, y realiza preferentemente un Pull Request `develop → main`.
10. Si aparece un conflicto, fallo de prueba o regresión durante la promoción, detén el proceso, corrige en `develop`, vuelve a probar y solicita nuevamente autorización.

### Regla principal

```text
develop = desarrollo, pruebas y correcciones
main    = versión aprobada para producción
```

El paso a `main` siempre requiere aprobación humana expresa, incluso cuando todas las pruebas hayan pasado.
