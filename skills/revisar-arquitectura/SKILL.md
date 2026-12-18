---
name: revisar-arquitectura
description: Revisa si el código cumple el patrón arquitectónico del proyecto (clean architecture, hexagonal o capas) según las reglas de .claude/arquitectura.md, y reporta incumplimientos con archivo, línea y corrección. Usar cuando se pida revisar la arquitectura, las capas o las dependencias entre módulos, o antes de abrir un PR en proyectos Angular/TypeScript.
---

# Revisar arquitectura

Solo reporta. No corrijas nada salvo que se pida.

## 1. Cargar las reglas

Busca `.claude/arquitectura.md` en el repo.

- **Si existe:** úsalo como única fuente de reglas. No agregues reglas propias.
- **Si no existe:** no revises todavía. Arma una propuesta con `plantilla-reglas.md` (en la carpeta de esta skill) a partir de:
  - la estructura de carpetas (`src/` hasta 3 niveles)
  - los alias de `tsconfig.json` (`paths`)
  - la configuración que ya exista de `eslint-plugin-boundaries`, `dependency-cruiser` o `@nx/enforce-module-boundaries`
  Muéstrala, marca lo que supusiste y espera la confirmación antes de guardarla y revisar.
- Si una regla es ambigua para un caso concreto, pregunta. No la interpretes a favor ni en contra.

## 2. Definir el alcance

- **Por defecto, solo lo que cambia en la rama:** `git diff --name-only <base>...HEAD` más los cambios en stage y sin stage. La rama base sale de las reglas o, si no está, la primera que exista entre `develop`, `main` y `master`. Dila en el reporte.
- **Revisión completa** solo si se pide explícitamente.
- Dentro del diff, reporta solo lo que tocan las líneas cambiadas. Lo anterior que esté mal va como **heredado**, solo con el total.
- Omite los archivos que las reglas marquen como excepción.

## 3. Revisar las dependencias (sin interpretación)

1. Si el proyecto tiene `eslint-plugin-boundaries`, `dependency-cruiser` o reglas de Nx, ejecútalos sobre los archivos del alcance y usa su resultado.
2. Si no tiene ninguno:
   - extrae los `import` de cada archivo
   - resuelve las rutas relativas y los alias de `tsconfig`
   - asigna cada archivo a su capa según las carpetas de las reglas
   - compara con "puede importar" de cada capa
   - revisa los **barrel files** (`index.ts`): un import desde un barrel puede esconder un cruce de capas
3. Si no hay herramienta automática, recomiéndala **una vez** al final del reporte, con la configuración equivalente a las reglas.

## 4. Revisar con criterio

Lo que un script no detecta. Revisa solo las capas que existan en las reglas.

**Presentación (componentes, páginas):**
- inyecta `HttpClient` o un repositorio en vez de un caso de uso o facade
- tiene reglas de negocio (cálculos, validaciones de dominio, decisiones de flujo)
- recibe o arma DTOs de la API en vez de entidades
- maneja errores HTTP crudos (`HttpErrorResponse`)

**Aplicación (casos de uso):**
- depende de una implementación en vez del puerto
- hace más de una cosa
- solo pasa los datos al repositorio, sin lógica → señal de alerta, no incumplimiento

**Dominio:**
- usa APIs del framework o de infraestructura no permitidas por las reglas
- entidades sin comportamiento cuando las reglas piden modelo rico → señal

**Infraestructura (adaptadores):**
- no implementa el puerto que le corresponde
- devuelve DTOs en vez de entidades (falta el mapper)
- deja salir errores técnicos sin traducirlos a errores de dominio

**Module federation** (si las reglas lo incluyen):
- un remote importa código del host o de otro remote
- el contrato entre host y remote no está tipado en un lugar compartido

## 5. Reporte

```
## Arquitectura: N incumplimientos · M señales
Alcance: diff contra <base> · X archivos · reglas: .claude/arquitectura.md

### Incumplimientos
1. [ruta/archivo.ts:42](ruta/archivo.ts#L42) · <regla>
   Qué pasa: <una línea>
   Corrección: <concreta: qué mover, qué inyectar, qué crear>

### Señales de alerta
1. [ruta:línea](…) · <qué se ve y por qué podría estar bien>

### Heredado
<N incumplimientos fuera del diff. Revisión completa: pedir "revisión completa".>
```

- Ordena por impacto: primero las dependencias invertidas, después la lógica fuera de lugar y al final la organización.
- Si hay más de 15 hallazgos, muestra los 15 más importantes y el total.
- Si no hay hallazgos, dilo en una línea, con el alcance revisado.
