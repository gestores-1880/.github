## Resumen
<!-- 1-3 frases: qué problema resuelve o qué capacidad añade, para quién y en qué parte del sistema. -->

## Contexto
<!-- Por qué se realiza este cambio, decisiones técnicas relevantes y links asociados. -->
**Jira:** [TICKET-KEY](https://your-domain.atlassian.net/browse/TICKET-KEY)

## Tipo de cambio
<!-- Marca con una [x] la opción correspondiente -->
- [ ] Bug fix (cambio que corrige un problema sin romper compatibilidad)
- [ ] Nueva funcionalidad (cambio que añade funcionalidad sin romper compatibilidad)
- [ ] Breaking change (cambio que altera el comportamiento existente de la API o modelos)
- [ ] Refactor / Deuda técnica / Optimización
- [ ] Documentación / CI / Configuración

## Cambios principales
<!-- Explica los cambios clave y decisiones de implementación (no es necesario listar cada archivo modificado). -->
- 

## Fuera de alcance (Opcional)
<!-- Detalla qué NO incluye esta PR a propósito para acotar el scope de la revisión. -->
- 

## Consideraciones de despliegue / Impacto
<!-- Marca si aplica alguno de los siguientes puntos -->
- [ ] Requiere migraciones de base de datos
- [ ] Requiere nuevas variables de entorno o cambios en `.env`
- [ ] Actualiza dependencias (`requirements` / Dockerfile)
- [ ] Ninguna de las anteriores

## Plan de pruebas
<!-- Comandos y pasos ejecutados para validar la solución. -->
- [ ] Tests unitarios/integración ejecutados (`pytest`)
- [ ] Comprobación manual de endpoint o comando:
```bash
# Ejemplo: docker compose run --rm django pytest
```

## Regresión
<!-- Obligatoria en PRs a develop. Una sola línea, sin comentarios en la misma línea.
     IDs: columna ID de .board/regression-contracts.md (minúsculas, dígitos y guiones).
     all = suite completa | none = no correr E2E | lista = subset -->
regression-e2e: none
