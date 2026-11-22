<img src="https://go-skill-icons.vercel.app/api/icons?i=git" alt="Git" width="48">

# Git: guardar, revisar y publicar cambios

Git guarda la historia del código en tu ordenador. GitHub aloja esa historia para que el grupo la vea y la revise. Son dos cosas distintas: puedes trabajar con Git todo el día sin tocar GitHub.

El objetivo no es "subir archivos": es que cualquiera del grupo pueda ver **qué cambió, quién lo cambió y por qué**, y pueda volver atrás.

## 1. Configuración (una sola vez)

```bash
git --version                                    # en macOS puede pedirte instalar las herramientas de Xcode
git config --global user.name "Nombre Apellido"
git config --global user.email "tu@correo"
git config --global init.defaultBranch main
git config --global pull.ff only                 # ver sección 6
```

El correo es el que aparecerá en cada commit, de forma pública y permanente. Usa el mismo que tengas en GitHub.

Para no escribir la contraseña cada vez, instala [GitHub CLI](https://cli.github.com) y autentícate una vez:

```bash
gh auth login     # elige GitHub.com → HTTPS → autenticar con el navegador
```

## 2. Clonar un repositorio

Clonar es traerse una copia completa, con toda su historia. Se hace **una vez por repositorio**.

```bash
cd /ruta/donde/guardas/el/codigo   # una carpeta tuya de proyectos, no el Escritorio ni Descargas
git clone https://github.com/liquid-biopsy-group/NOMBRE-DEL-REPO.git # La ULR la puedes copiar de github en la pestaña Code
cd NOMBRE-DEL-REPO
git remote -v                      # confirma de dónde viene
git status                         # confirma que estás dentro y limpio
```

- **Nunca clones un repositorio dentro de otro repositorio.** El de dentro deja de verse y se pierde el rastro.
- Si ya tienes la copia, **no vuelvas a clonar**: actualízala (sección 6).

## 3. Qué no entra nunca en un repositorio

- **Datos de pacientes**: identificadores, fechas de nacimiento, informes, y cualquier captura de pantalla que los muestre.
- **Datos reales**: FASTQ, BAM, VCF y resultados. Se quedan en su almacenamiento autorizado.
- **Credenciales**: tokens, contraseñas, claves de API.
- **Rutas reales a datos sensibles**. En el repositorio van rutas de ejemplo; las tuyas, en un archivo local ignorado (ver [[Snakemake]], sección 4).

Cómo evitarlo en la práctica:

```bash
cat .gitignore          # antes de añadir nada: ¿está cubierto lo que no debe subir?
git status              # qué hay cambiado y qué hay nuevo
git add RUTA/ARCHIVO    # añade por ruta
git diff --cached       # LEE esto: es exactamente lo que vas a publicar
```

- **Nunca `git add .`** sin haber mirado antes qué arrastra.
- `git diff` **no** muestra los archivos nuevos sin seguimiento: esos solo salen en `git status`.
- Si algo sensible ya se ha subido, borrarlo en un commit nuevo **no lo quita de la historia**. 

## 4. El ciclo de un cambio

Un cambio = una rama = un Pull Request.

```bash
git switch main
git pull --ff-only                       # parte de lo último que hay publicado
git switch -c fix/nombre-corto           # crea la rama y te cambia a ella

# ... editas los archivos ...

git diff                                 # qué has cambiado
git add workflow/Snakefile               # añade por ruta
git diff --cached                        # qué vas a guardar exactamente
git commit -m "Explica el cambio"
git push -u origin fix/nombre-corto      # sube la rama
```

- **No se trabaja directamente sobre `main`.** Ni siquiera para un cambio de una línea.
- Nombres de rama: `fix/`, `feat/`, `docs/` o `chore/` + dos o tres palabras con guiones.
- **Un commit = un cambio con sentido.** El mensaje dice qué cambia y por qué.
- `push` sube **commits**, no los archivos que siguen modificados sin guardar. 

## 5. El Pull Request

El `push` solo sube la rama. Para incorporarla a `main`:

1. En GitHub, abre el **Pull Request** de tu rama hacia `main`.
2. Describe en dos líneas qué cambia y qué habría que mirar.
3. Abre la pestaña **Files changed** y **léela entera**. Es la última oportunidad de ver lo que se publica.
4. Cuando esté aprobado, **merge**.

Después, vuelve a `main` y actualiza:

```bash
git switch main
git pull --ff-only
```

## 6. Actualizar sin romper la historia

```bash
git pull --ff-only
```

`--ff-only` significa "solo avanza si puedes": si tu copia y el remoto han divergido, **se detiene y te avisa** en vez de inventar una fusión. Eso es lo que queremos. Por eso lo pusimos en la configuración global (sección 1).

**Si el push te lo rechazan**, es que en GitHub hay commits que tú no tienes. Mira primero qué hay:

```bash
git fetch
git log --oneline main..origin/main    # lo que hay publicado y no tienes
```

Después, con tu trabajo guardado y el estado limpio:

```bash
git pull --rebase
```

`--rebase` reaplica tus commits encima de los del remoto. **Cambia el identificador de tus commits** aunque el contenido se mantenga, así que úsalo solo con commits **tuyos que todavía no estén publicados**.

> **Nunca uses `push --force` sobre `main` ni sobre una rama que otra persona esté revisando.** Si parece la única salida, para y pregunta.

## 7. Comandos útiles

| Comando | Para qué |
|---|---|
| `git status` | Qué has cambiado, qué está preparado y en qué rama estás |
| `git diff` | Cambios aún sin preparar (no muestra archivos nuevos) |
| `git diff --cached` | Lo que entra en el próximo commit |
| `git log --oneline -10` | Los diez últimos commits |
| `git log --oneline -- RUTA` | La historia de un archivo concreto |
| `git switch main` | Cambiar de rama |
| `git switch -c nombre` | Crear una rama y cambiar a ella |
| `git branch` | Ver tus ramas |
| `git restore RUTA` | Descartar los cambios sin guardar de un archivo (no se recuperan) |
| `git restore --staged RUTA` | Sacar un archivo de lo preparado, sin perder el cambio |
| `git show HASH` | Ver un commit entero |

## 8. Si algo falla

| Situación | Qué hacer |
|---|---|
| `Updates were rejected` al hacer push | El remoto tiene commits que no tienes: sección 6 |
| `Your branch and 'origin/main' have diverged` | No fuerces nada. Mira `git log --oneline main..origin/main` y pregunta |
| `fatal: not a git repository` | No estás dentro del repositorio: `pwd` y `cd` |
| He hecho commit en `main` sin querer | No lo publiques aún. Se puede mover a una rama. |
| He subido algo que no debía | **Avisa inmediatamente.** Borrarlo en un commit nuevo no lo quita de la historia |
| `git status` muestra `??` después de un push correcto | Son archivos nuevos sin commit: el push no los incluye |

## 9. Antes de abrir un Pull Request

- [ ] `git status` no muestra nada que no quieras publicar.
- [ ] He leído `git diff --cached` entero.
- [ ] No hay datos de pacientes, resultados reales, credenciales ni rutas reales.
- [ ] El `.gitignore` cubre `logs/`, `results/`, la configuración local y los entornos.
- [ ] El `environment.yml` está actualizado si cambiaron las dependencias (ver [[Conda]]).
- [ ] El README explica cómo ejecutar lo que he cambiado.
