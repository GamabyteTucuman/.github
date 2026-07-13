# 🛠️ Guía de Contribución y Estándares

Para mantener el orden, la legibilidad y facilitar la integración en nuestros proyectos, todo el equipo debe seguir estas directrices para la gestión de ramas (branches) y la estructura de los commits.

## Repositorios
Cada contexto de desarrollo requiere de **dos** repositorios uno para el desarrollo y otro para levantarse en producción.
La estructura de los nombres debe seguir la siguiente estructura:
`<nombre-proyecto>-<tipo>` donde `<tipo>` es **dev** o **prod**.

## 🌿 1. Estrategia de Ramas (Branching)

Nuestra estrategia se basa en mantener un historial limpio, estructurado y seguro. Usamos un flujo de trabajo donde la rama principal siempre debe ser estable y funcional.

**Rama Principal:**
* `main`: Es la fuente de la verdad y refleja la versión estable del proyecto. **Nunca** se debe hacer un commit directo a esta rama; todos los cambios deben integrarse a través de un Pull Request / Merge Request.

**Ramas de Trabajo (Temporales):**
Toda nueva funcionalidad o corrección debe desarrollarse en una rama separada, creada a partir de la versión más reciente de `main`. El prefijo de la rama debe coincidir con el propósito del trabajo:

* `feature/<nombre-descriptivo>`: Para desarrollar nuevas características o módulos.
  * *Ejemplo:* `feature/core-distributed` o `feature/dashboard-integration`
* `fix/<nombre-descriptivo>` o `bugfix/<nombre-descriptivo>`: Para solucionar errores no críticos detectados en el desarrollo.
  * *Ejemplo:* `bugfix/negative-stock`
* `hotfix/<nombre-descriptivo>`: Para solucionar errores críticos y urgentes (generalmente fallos graves o vulnerabilidades en un entorno productivo).
  * *Ejemplo:* `hotfix/out-of-memory-main-loop`
* `docs/<nombre-descriptivo>`: Para tareas exclusivas de documentación (opcional, útil para cambios grandes en la arquitectura documental).
  * *Ejemplo:* `docs/update-srs`

**Reglas de Nomenclatura:**
* Utiliza siempre minúsculas.
* Separa las palabras con guiones medios (`-`).
* Sé conciso pero lo suficientemente específico. Evita nombres genéricos como `feature/new-cuntion` o `feature/code-slk`.

## 📝 2. Convención de Commits
Usamos [Conventional Commits](https://www.conventionalcommits.org/). Esto nos permite leer el historial fácilmente y comprender qué hace cada cambio sin tener que mirar el código.

Estructura:
`<tipo>(<scope opcional>): <descripción corta en imperativo>`

**Tipos principales:**
* `feat:` Nueva característica o funcionalidad.
* `fix:` Solución de un bug.
* `docs:` Cambios exclusivos en la documentación.
* `refactor:` Un cambio de código que no arregla un bug ni añade una característica, pero mejora la estructura interna.
* `chore:` Actualización de dependencias, configuración del entorno, etc.

**Ejemplos de uso diario:**
* `feat(ALFA): inicializar arquitectura distribuida core`
* `fix: resolver excepción de puntero nulo en el controlador de usuarios`
* `docs: actualizar el README con diagramas de arquitectura`
* `chore(deps): actualizar Entity Framework Core a la versión más reciente`

## 🚀 3. Flujo de Trabajo (El Día a Día)
1. Asegúrate de estar en la última versión: `git checkout main` y `git pull`.
2. Crea tu rama de trabajo: `git checkout -b feature/mi-funcionalidad`.
3. Escribe tu código y haz commits atómicos siguiendo la convención.
4. Sube tu rama al servidor: `git push origin feature/mi-funcionalidad`.
5. Una vez confirmado por todos, en su defecto la mayoría, se realiza el merge (con sus repectivos trabajos de saniamiento).

## 3. Flujo Inicial
1. Clonas el repositorio de desarrollo. En caso de no existir debes de crearlo con la estructura `<nombre-repositorio>-dev`.
2. Creas tu rama de trabajo: `git checkout -b <tipo>(<scope opcional>)/<nombre>`.
3. Escribe tu código y haz commits atómicos siguiendo la convencion.
4. Sube tu rama al servidor: `git push origin ...`
5. Una vez confirmado por todos, en su defecto la mayoria, se realiza el merge (con el respectivo trabajo de verificacion) en la rama `main`.

### Flujo de Deploy
Al terminarse el desarrollo en el repositorio de desarrollo, se deben de pushear los cambios aprobados al repositorio de deploy, con el comando `git push production`. 