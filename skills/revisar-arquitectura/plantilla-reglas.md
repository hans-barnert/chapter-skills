# Reglas de arquitectura

> Este archivo se guarda en `.claude/arquitectura.md` del proyecto y lo usa la skill `revisar-arquitectura`.
> Los valores son un ejemplo de clean architecture en Angular: ajústalos a tu proyecto.

## Patrón

Clean architecture. Las dependencias apuntan hacia adentro: presentación → aplicación → dominio. Infraestructura implementa los puertos del dominio.

Rama base para comparar: `develop`

## Capas

| Capa | Carpetas | Puede importar | No puede importar |
|---|---|---|---|
| Dominio | `src/app/core/domain/**` | solo dominio | `@angular/*`, `rxjs`, aplicación, infraestructura, presentación |
| Aplicación | `src/app/core/application/**` | dominio, `@angular/core` (solo `Injectable`, `inject`), `rxjs` | infraestructura, presentación, `@angular/common/http` |
| Infraestructura | `src/app/infrastructure/**` | dominio, `@angular/common/http`, `rxjs` | aplicación, presentación |
| Presentación | `src/app/presentation/**`, `src/app/features/**` | aplicación, dominio (solo entidades y tipos), `@angular/*` | infraestructura, `@angular/common/http` |
| Compartido | `src/app/shared/**` | nada de las capas anteriores | todas las capas |

## Convenciones

- **Puertos:** `abstract class` en `core/domain/repositories/`, con el nombre del concepto (`UserRepository`).
- **Implementaciones:** en `infrastructure/repositories/`, con sufijo por tecnología (`UserHttpRepository`).
- **Mappers:** en `infrastructure/mappers/`. Los DTOs no salen de infraestructura.
- **Inyección:** se enlaza puerto e implementación en `app.config.ts` o en los `providers` de la feature: `{ provide: UserRepository, useClass: UserHttpRepository }`.
- **Errores:** infraestructura traduce los errores HTTP a errores de dominio (`core/domain/errors/`).
- **Modelo de dominio:** anémico permitido / rico requerido ← elegir uno.

## Module federation

- Host: `apps/shell` · Remotes: `apps/<remote>`
- Un remote no importa código del host ni de otro remote.
- Contratos compartidos en: `libs/contracts/**`

## Excepciones

- Tests (`**/*.spec.ts`): pueden importar de cualquier capa.
- `src/main.ts`, `app.config.ts`, `app.routes.ts`: composición, pueden importar de cualquier capa.
- <otras, con motivo>