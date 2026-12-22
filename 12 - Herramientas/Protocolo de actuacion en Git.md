# Protocolo de actuación en Git

Este documento explica **qué hacer, paso a paso, en cada situación** cuando dos personas trabajan en el mismo repositorio con dos ramas principales: `main` y `dev`.

Los ejemplos usan a **Persona A** (escribe el código) y **Persona B** (lo revisa). En el día a día los papeles se intercambian: quien hoy revisa, mañana desarrolla.

---

## Índice

1. [Conceptos básicos](#1-conceptos-básicos)
2. [Reglas de oro](#2-reglas-de-oro)
3. [Las ramas del proyecto](#3-las-ramas-del-proyecto)
4. [Comandos para orientarte](#4-comandos-para-orientarte)
5. [Flujo normal: de una tarea nueva a `dev`](#5-flujo-normal-de-una-tarea-nueva-a-dev)
6. [Pasar los cambios de `dev` a `main`](#6-pasar-los-cambios-de-dev-a-main)
7. [Escenarios](#7-escenarios)
8. [Proteger las ramas `main` y `dev`](#8-proteger-las-ramas-main-y-dev)
9. [Chuleta de comandos](#9-chuleta-de-comandos)

---

## 1. Conceptos básicos

Si ya conoces estos términos, puedes saltar a las [Reglas de oro](#2-reglas-de-oro).

### Glosario

| Término | Qué significa |
|---------|---------------|
| **Repositorio** | La carpeta del proyecto junto con todo su historial de cambios. |
| **Repositorio local** | La copia del repositorio que tienes en tu ordenador. Ahí trabajas. |
| **Repositorio remoto** | La copia del repositorio que está en GitHub. Es la que compartís las dos personas. |
| **`origin`** | El nombre que Git da al repositorio remoto. Por eso los comandos dicen `git push origin ...` o `git pull origin ...`. |
| **Commit** | Una "foto" del proyecto en un momento dado, con un mensaje que explica qué cambió. El historial es una cadena de commits. |
| **`git add`** | Elige qué cambios irán en el próximo commit. Hasta que no haces `git add`, Git sabe que el archivo cambió, pero no lo incluye en el commit. |
| **Rama (branch)** | Una línea de trabajo independiente. Lo que haces en una rama no afecta a las demás hasta que se fusionan. |
| **`git checkout`** | Cambia de una rama a otra. Los archivos de tu carpeta pasan a ser los de esa rama. |
| **`git push`** | Sube tus commits del repositorio local al remoto (GitHub). |
| **`git pull`** | Descarga los commits nuevos del remoto y los añade a tu rama local. |
| **`git fetch`** | Descarga la información del remoto (ramas y commits nuevos) sin cambiar tus ramas locales. |
| **Merge (fusionar)** | Juntar los cambios de una rama en otra. Por ejemplo, llevar `feature/login` a `dev`. |
| **Conflicto** | Ocurre cuando dos ramas han cambiado las mismas líneas de un archivo y Git no sabe con cuál quedarse. Lo tienes que decidir tú. |
| **Rebase** | Recolocar tus commits encima de la versión más reciente de otra rama. Se explica abajo con un dibujo. |
| **Pull Request (PR)** | Una petición en GitHub para fusionar una rama en otra. Permite que la otra persona revise el código antes de fusionarlo. |
| **Squash** | Juntar varios commits en uno solo. |
| **Stash** | Un cajón donde guardar temporalmente cambios sin hacer commit. |
| **Tag** | Una etiqueta con nombre (por ejemplo, `v1.0.0`) que marca un commit concreto, normalmente una versión. |

### Qué es un rebase, explicado con un dibujo

Cada letra es un commit. Las líneas unen cada commit con el anterior.

**1. Creas tu rama `feature/login` a partir de `dev`.** En ese momento `dev` tiene los commits `A` y `B`. Tú haces dos commits: `X` e `Y`.

```text
dev:             A───B
                      \
feature/login:         X───Y
```

**2. Mientras trabajas, tu compañero fusiona su trabajo en `dev`.** Aparece el commit `C` en `dev`. Tu rama no lo tiene.

```text
dev:             A───B───C
                      \
feature/login:         X───Y
```

**3. Haces `git rebase dev` en tu rama.** Git "despega" tus commits `X` e `Y` y los vuelve a "pegar" encima de `C`:

```text
dev:             A───B───C
                          \
feature/login:             X'──Y'
```

Es como si hubieras creado tu rama **hoy**, a partir del `dev` más reciente, y hubieras hecho tus cambios encima.

**¿Para qué sirve?**

- Tu rama incluye lo último de `dev`, así que puedes probar tu código junto con el de tu compañero.
- Si hay conflictos, aparecen en **tu rama** y los resuelves tú antes de crear el PR, no al fusionar en `dev`.
- El historial queda en línea recta y es más fácil de leer.

**¿Por qué `X'` e `Y'` y no `X` e `Y`?**

Los commits recolocados tienen el mismo contenido, pero Git los considera commits **nuevos**: el rebase **reescribe el historial**. Esto tiene dos consecuencias:

- Si ya habías subido tu rama a GitHub, tendrás que subirla con `git push --force-with-lease` (ver [Escenario D](#escenario-d-git-push-es-rechazado)).
- **Nunca se hace rebase sobre `dev` ni `main`**: reescribirías commits que tu compañero ya tiene y le causarías problemas graves. Solo sobre tu propia rama `feature/...`.

---

## 2. Reglas de oro

1. **Nunca trabajes directamente en `main` ni en `dev`.** Crea siempre una rama de trabajo (`feature/...`, `bugfix/...` o `chore/...`) a partir de `dev`.
2. **Los cambios solo entran en `dev` o en `main` mediante un Pull Request (PR)**, nunca con un `git push` directo.
3. **Cada PR lo revisa la otra persona** antes de fusionarlo.
4. **Haz `rebase` solo sobre tu propia rama `feature/...`**, nunca sobre `dev` ni `main`.
5. **Antes de empezar algo nuevo, actualiza `dev`** (`git pull origin dev`).
6. **Si no sabes en qué rama estás, ejecuta `git status`** antes de hacer nada.

---

## 3. Las ramas del proyecto

| Rama | Para qué sirve | ¿Quién escribe en ella? |
|------|----------------|-------------------------|
| `main` | Versión estable, lista para producción. | Solo mediante PR desde `dev`. |
| `dev` | Rama de desarrollo, donde se juntan todas las funcionalidades. | Solo mediante PR desde ramas de trabajo (`feature/...`, `bugfix/...`, `chore/...`). |
| `feature/...`, `bugfix/...`, `chore/...` | Ramas temporales de trabajo (funcionalidad, corrección o mantenimiento). Salen de `dev`. | La persona que desarrolla esa funcionalidad. |

### Cómo nombrar las ramas que salen de `dev`

Las ramas de trabajo se nombran según **[Conventional Branch](<Conventional Branch.md>)**, que es la referencia en caso de duda. Aquí tienes el resumen de lo que necesitas para este protocolo.

El formato es siempre **`tipo/descripcion`**:

```text
feature/login
───┬─── ──┬──
   │      └── descripcion: qué se hace en la rama
   └───────── tipo: para qué sirve la rama
```

Tipos que se usan en las ramas que salen de `dev`:

| Tipo | Cuándo usarlo | Ejemplo |
|------|---------------|---------|
| `feature/` | Añadir una **nueva funcionalidad**. | `feature/login` |
| `bugfix/` | **Corregir un error** encontrado durante el desarrollo. | `bugfix/login-redirect` |
| `chore/` | **Tareas de mantenimiento** que no añaden funcionalidad (dependencias, configuración, documentación…). | `chore/update-dependencies` |

> `hotfix/` (corrección urgente en producción) y `release/` (preparar una versión) también existen en Conventional Branch, pero este protocolo no cubre su flujo: todo el trabajo sale de `dev` y llega a `main` mediante el PR de la [sección 6](#6-pasar-los-cambios-de-dev-a-main).

Reglas para la descripción:

- **Solo minúsculas y números**: `feature/login`, no `feature/Login`.
- **Palabras separadas por guiones** (`-`), sin espacios ni guiones bajos: `feature/api-client`, no `feature/api client` ni `feature/api_client`.
- **Sin guiones repetidos ni al principio o al final**: `feature/new-login`, no `feature/new--login` ni `feature/new-login-`.
- **Sin tildes, `ñ` ni caracteres especiales**: `feature/configuracion`, no `feature/configuración`.
- **Con el número de la issue, si la hay**, en minúsculas: `feature/issue-12-login`.
- **Corta y concreta**: `feature/registro`, no `feature/cosas` ni `feature/cambios-varios-del-formulario-de-registro-y-login`.

| ✅ Correcto | ❌ Incorrecto | Por qué |
|------------|--------------|---------|
| `feature/login` | `login` | Falta el tipo. |
| `feature/api-client` | `feature/API_Client` | Mayúsculas y guion bajo. |
| `feature/calculadora` | `feature/calculadora nueva` | Contiene un espacio. |
| `feature/configuracion` | `feature/configuración` | Contiene una tilde. |
| `bugfix/login-redirect` | `arreglo/login` | `arreglo` no es un tipo válido. |
| `feature/registro` | `feature/cambios` | No dice qué se hace. |

> En el resto del documento se usa `feature/...` como ejemplo, pero todo funciona igual con `bugfix/...` y `chore/...`.

Recorrido del código:

```text
feature/login  ──PR──>  dev  ──PR──>  main
 (desarrollo)       (integración)   (estable)
```

---

## 4. Comandos para orientarte

Úsalos siempre que tengas dudas. No cambian nada, solo muestran información.

```bash
git status                  # En qué rama estás y qué archivos has cambiado
git branch                  # Lista tus ramas locales (la actual lleva un *)
git branch -a               # Lista también las ramas del remoto (origin)
git log --oneline --graph   # Historial de commits resumido
```

Ejemplo de salida de `git status`:

```text
On branch feature/login
Changes not staged for commit:
        modified:   src/login.py
```

Esto quiere decir: estás en la rama `feature/login` y has modificado `src/login.py` sin hacer commit todavía.

---

## 5. Flujo normal: de una tarea nueva a `dev`

### Paso 1 · Actualizar `dev` (Persona A)

```bash
git checkout dev
git pull origin dev
```

Ahora tu `dev` local es igual que el `dev` de GitHub.

### Paso 2 · Crear tu rama de funcionalidad (Persona A)

```bash
git checkout -b feature/login
```

`-b` crea la rama y te cambia a ella. Compruébalo:

```bash
git branch
```

```text
  dev
* feature/login
  main
```

### Paso 3 · Trabajar y hacer commits pequeños (Persona A)

Cada vez que completes un trozo de trabajo con sentido:

```bash
git add .
git commit -m "feat: añadir validación de usuario en el login"
```

Consejos:

- Un commit = un cambio con sentido. Mejor varios commits pequeños que uno enorme.
- El mensaje explica **qué** hace el cambio: `"feat: añadir validación de usuario en el login"`, no `"cambios"`. Sigue la convención de [Conventional Commits](<Conventional Commits.md>) (`tipo: descripción`).
- Si solo quieres añadir un archivo concreto: `git add src/login.py`.

### Paso 4 · Mantener tu rama al día con `dev` (Persona A)

Mientras trabajas, tu compañero puede haber fusionado cosas en `dev`. Para incorporarlas a tu rama se usa `rebase` (si no sabes qué hace, mira [Qué es un rebase](#qué-es-un-rebase-explicado-con-un-dibujo)):

```bash
git checkout dev
git pull origin dev
git checkout feature/login
git rebase dev
```

- Si no aparece ningún conflicto, ya está: tu rama tiene lo último de `dev` y tus commits van encima.
- Si aparece un conflicto, sigue el [Escenario B](#escenario-b-aparece-un-conflicto-durante-el-rebase).

Hazlo **al menos antes de crear el PR**.

### Paso 5 · Subir tu rama a GitHub (Persona A)

La primera vez:

```bash
git push origin feature/login
```

> Si ya habías subido la rama antes y después hiciste un `rebase`, el push será rechazado. Mira el [Escenario D](#escenario-d-git-push-es-rechazado).

### Paso 6 · Crear el Pull Request en la web de GitHub (Persona A)

1. Abre el repositorio en GitHub.
2. Normalmente aparece un aviso amarillo con el botón **"Compare & pull request"**. Púlsalo.
   - Si no aparece: ve a la pestaña **"Pull requests"** → botón **"New pull request"**.
3. **Revisa las ramas en la parte superior (muy importante):**
   - `base:` → **`dev`**
   - `compare:` → **`feature/login`**

   GitHub suele proponer `main` como `base`. **Cámbialo a `dev`.**
4. Escribe un **título** claro. Ejemplo: `Login de usuario`.
5. En la **descripción** explica:
   - Qué hace la funcionalidad.
   - Cómo probarla.
   - La issue relacionada, si la hay. Ejemplo: `Closes #12`.
6. En la columna derecha, en **"Reviewers"**, pulsa el engranaje y selecciona a **Persona B**.
7. Pulsa **"Create pull request"**.
8. Avisa a tu compañero de que tiene un PR pendiente de revisar.

> **Sobre `Closes #12`:** GitHub solo cierra la issue automáticamente cuando el PR se fusiona en la **rama por defecto** del repositorio (normalmente `main`). Si tras fusionar en `dev` la issue sigue abierta, ciérrala a mano o espera al PR de `dev` a `main`.

### Paso 7 · Revisar el Pull Request (Persona B)

1. En GitHub, pestaña **"Pull requests"** → abre el PR.
2. Lee la descripción en la pestaña **"Conversation"**.
3. Ve a la pestaña **"Files changed"** para ver el código modificado:
   - En verde, las líneas añadidas. En rojo, las eliminadas.
   - Para comentar una línea: pasa el ratón sobre ella y pulsa el **"+"** azul. Escribe el comentario y pulsa **"Start a review"** (o **"Add review comment"** si ya habías empezado la revisión).
4. **(Opcional, recomendable) Probar el código en tu ordenador:**

   ```bash
   git fetch origin
   git checkout feature/login
   ```

   Prueba la funcionalidad. Al terminar, vuelve a `dev`:

   ```bash
   git checkout dev
   ```

5. Cuando termines, pulsa el botón **"Review changes"** (arriba a la derecha de "Files changed"). Escribe un comentario general y elige una opción:

   | Opción | Cuándo usarla |
   |--------|---------------|
   | **Comment** | Solo dejas comentarios, sin aprobar ni rechazar. |
   | **Approve** | Todo está bien. El PR se puede fusionar. |
   | **Request changes** | Hay algo que corregir antes de fusionar. |

6. Pulsa **"Submit review"**.

Si pides cambios, Persona A sigue el [Escenario C](#escenario-c-el-revisor-pide-cambios-en-el-pr).

### Paso 8 · Fusionar el PR en `dev` (Persona B, tras aprobar)

1. En la pestaña **"Conversation"** del PR, baja hasta el botón verde de fusión.
2. Pulsa la flecha del botón y elige **"Squash and merge"**.
3. Revisa el mensaje del commit (será el único commit que quede en `dev`) y pulsa **"Confirm squash and merge"**.
4. Pulsa **"Delete branch"** para borrar la rama `feature/login` de GitHub.

> **¿Por qué "Squash and merge"?** Junta todos los commits del PR en uno solo. Así cada funcionalidad queda en `dev` como un único cambio claro.

### Paso 9 · Limpiar y actualizar (las dos personas)

**Persona A** (autora de la rama):

```bash
git checkout dev
git pull origin dev
git branch -D feature/login
```

> Se usa `-D` (mayúscula) porque, tras un "Squash and merge", Git no reconoce que tus commits ya están en `dev` y `-d` (minúscula) se negaría a borrar la rama.

**Persona B**:

```bash
git checkout dev
git pull origin dev
```

Si Persona B descargó la rama para probarla, también puede borrarla:

```bash
git branch -D feature/login
```

Si tienes una rama propia a medias, actualízala ahora con `dev` (ver [Escenario A](#escenario-a-tu-compañero-ha-fusionado-algo-en-dev-mientras-trabajabas)).

---

## 6. Pasar los cambios de `dev` a `main`

Se hace de vez en cuando, cuando `dev` tiene una versión estable (por ejemplo, al terminar un entregable).

### Paso 1 · Crear el PR de `dev` a `main` (una persona)

1. En GitHub: pestaña **"Pull requests"** → **"New pull request"**.
2. Ramas:
   - `base:` → **`main`**
   - `compare:` → **`dev`**
3. Título, por ejemplo: `Versión 1.0.0`. En la descripción, resume las funcionalidades incluidas.
4. Asigna a la otra persona en **"Reviewers"** y pulsa **"Create pull request"**.

### Paso 2 · Revisar y aprobar (la otra persona)

Igual que en el [Paso 7 del flujo normal](#paso-7--revisar-el-pull-request-persona-b): "Files changed" → "Review changes" → **Approve** → "Submit review".

### Paso 3 · Fusionar con "Create a merge commit"

1. En el botón de fusión, elige **"Create a merge commit"**.
2. Pulsa **"Confirm merge"**.
3. **No borres la rama `dev`.** Es permanente.

> **No uses "Squash and merge" aquí.** Juntaría todo `dev` en un solo commit y se perdería el historial de las funcionalidades.

### Paso 4 · Actualizar `main` en local (las dos personas)

```bash
git checkout main
git pull origin main
git checkout dev
```

### Paso 5 (opcional) · Marcar la versión con un tag

```bash
git checkout main
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
git checkout dev
```

---

## 7. Escenarios

### Escenario A: tu compañero ha fusionado algo en `dev` mientras trabajabas

**Situación:** estás en `feature/registro` y Persona B te avisa de que ha fusionado `feature/login` en `dev`.

**Qué hacer:**

1. Guarda tu trabajo en un commit (o usa `git stash`, ver [Escenario E3](#e3-tienes-cambios-a-medias-y-necesitas-cambiar-de-rama)):

   ```bash
   git add .
   git commit -m "feat: añadir primeros campos del formulario de registro"
   ```

2. Actualiza `dev` y haz rebase:

   ```bash
   git checkout dev
   git pull origin dev
   git checkout feature/registro
   git rebase dev
   ```

3. Si hay conflictos → [Escenario B](#escenario-b-aparece-un-conflicto-durante-el-rebase).
4. Si ya habías subido la rama a GitHub, el siguiente push necesitará `--force-with-lease` → [Escenario D](#escenario-d-git-push-es-rechazado).

---

### Escenario B: aparece un conflicto durante el rebase

**Situación:** ejecutas `git rebase dev` y ves algo así:

```text
CONFLICT (content): Merge conflict in src/login.py
error: could not apply a1b2c3d... feat: añadir validación de usuario en el login
```

Significa que tú y tu compañero habéis cambiado **las mismas líneas** del mismo archivo, y Git no sabe con cuál quedarse.

**Qué hacer:**

1. Mira qué archivos tienen conflicto:

   ```bash
   git status
   ```

   Aparecen como `both modified:`.

2. Abre el archivo. Verás unas marcas como estas:

   ```text
   <<<<<<< HEAD
   max_intentos = 5
   =======
   max_intentos = 3
   >>>>>>> a1b2c3d (feat: añadir validación de usuario en el login)
   ```

   - Entre `<<<<<<< HEAD` y `=======`: lo que **ya está en `dev`**.
   - Entre `=======` y `>>>>>>>`: **tu cambio**.

   > Durante un rebase, `HEAD` es la versión de `dev`, no la tuya. Es al revés de lo que parece.

3. Edita el archivo para dejar el código como debe quedar y **borra las tres líneas de marcas** (`<<<<<<<`, `=======`, `>>>>>>>`). Por ejemplo:

   ```text
   max_intentos = 3
   ```

   Si no sabes qué versión es la buena, **pregunta a tu compañero** antes de decidir.

4. Marca el archivo como resuelto:

   ```bash
   git add src/login.py
   ```

5. Continúa el rebase:

   ```bash
   git rebase --continue
   ```

   Puede abrirse un editor con el mensaje del commit. Guarda y ciérralo sin cambiar nada.

6. Si aparece otro conflicto (en otro de tus commits), repite los pasos 1 a 5.

7. Cuando termine, `git status` mostrará tu rama sin rebase en curso. Prueba que el código funciona.

**Si te lías y quieres volver a como estaba todo antes del rebase:**

```bash
git rebase --abort
```

Tu rama vuelve exactamente al estado anterior a `git rebase dev`. No se pierde nada.

---

### Escenario C: el revisor pide cambios en el PR

**Situación:** Persona B ha enviado su revisión con **"Request changes"** y comentarios.

**Qué hace Persona A:**

1. Lee los comentarios en la pestaña **"Conversation"** o **"Files changed"** del PR.
2. En tu terminal, vuelve a tu rama:

   ```bash
   git checkout feature/login
   ```

3. Haz las correcciones y crea un commit:

   ```bash
   git add .
   git commit -m "fix: corregir mensaje de error del login según revisión"
   ```

4. Sube los cambios:

   ```bash
   git push origin feature/login
   ```

   **El PR se actualiza solo.** No hay que crear otro PR.

5. En GitHub, responde a cada comentario (por ejemplo, "Corregido") y pulsa **"Resolve conversation"**.
6. En la columna derecha, junto al nombre de Persona B en "Reviewers", pulsa el icono de **volver a pedir revisión** (flechas circulares, "Re-request review").

**Qué hace Persona B:** vuelve al [Paso 7](#paso-7--revisar-el-pull-request-persona-b) y revisa de nuevo. Si todo está bien, **Approve** y fusiona ([Paso 8](#paso-8--fusionar-el-pr-en-dev-persona-b-tras-aprobar)).

---

### Escenario D: `git push` es rechazado

**Situación:** al hacer `git push origin feature/login` ves:

```text
 ! [rejected]        feature/login -> feature/login (non-fast-forward)
error: failed to push some refs
```

**Causa habitual:** hiciste un `rebase` después de haber subido la rama. El rebase reescribe tus commits y GitHub tiene la versión antigua.

**Qué hacer (solo en tu rama `feature/...`):**

```bash
git push --force-with-lease origin feature/login
```

- `--force-with-lease` sobrescribe la rama remota con la tuya, **pero se detiene** si alguien más ha subido algo a esa rama que tú no tienes. Es la versión segura de `--force`.
- **Nunca lo uses sobre `dev` ni `main`.**

---

### Escenario E: errores comunes

#### E1. Has empezado a programar en `dev` y aún no has hecho commit

**Situación:** `git status` dice `On branch dev` y tienes archivos modificados.

**Solución:** crea la rama ahora. Los cambios sin commit se van contigo a la nueva rama.

```bash
git checkout -b feature/login
```

Después sigue con normalidad (`git add .`, `git commit -m "..."`).

#### E2. Has hecho commit en `dev` por error (sin hacer push)

**Situación:** hiciste uno o más commits estando en `dev`.

**Solución:**

1. Crea una rama con esos commits y quédate en ella:

   ```bash
   git checkout -b feature/login
   ```

2. Vuelve a `dev` y déjala igual que la de GitHub:

   ```bash
   git checkout dev
   git reset --hard origin/dev
   ```

3. Vuelve a tu rama para seguir trabajando:

   ```bash
   git checkout feature/login
   ```

> `git reset --hard` borra los cambios de la rama en la que estás. Hazlo **solo después del paso 1**, cuando tus commits ya están a salvo en `feature/login`.

#### E3. Tienes cambios a medias y necesitas cambiar de rama

**Situación:** estás en `feature/registro`, no quieres hacer commit todavía y tienes que ir a otra rama (por ejemplo, para revisar el PR de tu compañero).

**Solución:** guarda los cambios temporalmente con `stash`:

```bash
git stash
git checkout dev
```

Cuando vuelvas:

```bash
git checkout feature/registro
git stash pop
```

`git stash pop` recupera los cambios guardados. Para ver lo que tienes guardado: `git stash list`.

#### E4. El mensaje del último commit está mal (sin hacer push)

```bash
git commit --amend -m "Mensaje correcto"
```

#### E5. Se te olvidó añadir un archivo al último commit (sin hacer push)

```bash
git add archivo-olvidado.py
git commit --amend --no-edit
```

> `--amend` reescribe el último commit. Si ese commit ya estaba subido a tu rama `feature/...`, el siguiente push necesitará `--force-with-lease` ([Escenario D](#escenario-d-git-push-es-rechazado)).

#### E6. Has creado el PR hacia `main` en lugar de hacia `dev`

**Solución:** en el PR, pulsa **"Edit"** junto al título y cambia la rama `base` a `dev`. No hace falta cerrar el PR.

#### E7. `git branch -d` no te deja borrar la rama

**Situación:**

```text
error: the branch 'feature/login' is not fully merged.
```

**Causa:** el PR se fusionó con "Squash and merge" y Git no reconoce tus commits originales dentro de `dev`.

**Solución:** comprueba en GitHub que el PR está fusionado (estado **"Merged"**) y bórrala con:

```bash
git branch -D feature/login
```

---

## 8. Proteger las ramas `main` y `dev`

Por defecto, GitHub permite hacer `git push origin dev` o `git push origin main` directamente desde la terminal. Para obligar a que todo pase por un PR revisado, se pueden **proteger** las ramas.

> **Disponibilidad:** en repositorios **públicos** está disponible en todos los planes. En repositorios **privados**, requiere un plan de pago de GitHub (Pro, Team o superior).

### Requisito previo: la otra persona debe ser colaboradora

**Settings** → **Collaborators** → **Add people** → busca su usuario de GitHub. La otra persona debe aceptar la invitación. Sin esto no puede revisar PRs.

### Pasos (los hace quien administra el repositorio)

1. En el repositorio, ve a **Settings** → **Branches**.
2. Pulsa **"Add branch protection rule"** (en algunas versiones aparece como **"Add classic branch protection rule"**).
3. En **"Branch name pattern"** escribe: `main`.
4. Marca:
   - **Require a pull request before merging** → impide el push directo.
     - Dentro, marca **Require approvals** y deja **1** aprobación. Como nadie puede aprobar su propio PR, siempre tendrá que aprobarlo la otra persona.
   - **Do not allow bypassing the above settings** → sin esto, el administrador del repositorio podría saltarse la regla.
5. Pulsa **"Create"**.
6. Repite los pasos 2 a 5 con el patrón `dev`.

### Comprobar que funciona

Desde la terminal, intenta subir algo directamente a `dev`:

```bash
git push origin dev
```

Si la protección está activa, GitHub lo rechaza con un mensaje que contiene `protected branch`. Así se confirma que la única forma de cambiar `dev` o `main` es mediante un PR aprobado.

---

## 9. Chuleta de comandos

| Quiero... | Comando |
|-----------|---------|
| Saber en qué rama estoy y qué he cambiado | `git status` |
| Ver mis ramas | `git branch` |
| Ver el historial resumido | `git log --oneline --graph` |
| Cambiar de rama | `git checkout nombre-rama` |
| Actualizar `dev` | `git checkout dev` y `git pull origin dev` |
| Crear una rama nueva desde `dev` | `git checkout dev`, `git pull origin dev`, `git checkout -b feature/nombre` |
| Hacer un commit | `git add .` y `git commit -m "Mensaje"` |
| Poner mi rama al día con `dev` | `git rebase dev` (estando en mi rama, con `dev` actualizada) |
| Continuar un rebase tras resolver un conflicto | `git add archivo` y `git rebase --continue` |
| Cancelar un rebase | `git rebase --abort` |
| Subir mi rama | `git push origin feature/nombre` |
| Subir mi rama tras un rebase | `git push --force-with-lease origin feature/nombre` |
| Descargar la rama de mi compañero para probarla | `git fetch origin` y `git checkout feature/nombre` |
| Guardar cambios a medias | `git stash` |
| Recuperar cambios guardados | `git stash pop` |
| Borrar mi rama local tras el merge | `git branch -D feature/nombre` |

### Flujo completo en un vistazo

```text
PERSONA A                                   PERSONA B
─────────                                   ─────────
git checkout dev
git pull origin dev
git checkout -b feature/login
  ... programar ...
git add .
git commit -m "..."
git checkout dev
git pull origin dev
git checkout feature/login
git rebase dev
git push origin feature/login
GitHub: crear PR (base: dev)  ───────────>  GitHub: revisar "Files changed"
                                            ¿Todo bien?
                              <───────────  No → "Request changes"
corregir, commit, push        ───────────>  Revisar de nuevo
                                            Sí → "Approve"
                                            "Squash and merge"
                                            "Delete branch"
git checkout dev                            git checkout dev
git pull origin dev                         git pull origin dev
git branch -D feature/login
```

---

## Ver también

- [Conventional Branch](<Conventional Branch.md>): cómo nombrar las ramas (`feature/...`, `bugfix/...`…).
- [Conventional Commits](<Conventional Commits.md>): cómo escribir los mensajes de *commit*.
