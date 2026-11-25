---
title: "Git: Guía completa para empezar desde cero"
description: "Una guía práctica sobre Git para desarrolladores: qué es, por qué usarlo, y todos los comandos esenciales que necesitas en el día a día."
pubDate: "2026-03-21"
heroImage: '../../../assets/blog/git-intro/git-logo.png'
tags: ['devops']
featured: false
---

## 1. ¿Qué es Git y por qué existe?

Git nació en 2005, y detrás está Linus Torvalds, el mismo que creó Linux. El kernel de Linux era un proyecto enorme, con muchísima gente mandando cambios, y hacía falta una forma de organizar todo aquello. Usaban BitKeeper, pero hubo problemas con la licencia y decidieron hacerse su propia herramienta. Tampoco nos va a sorprender: los de Linux son muy de hacerse sus propias herramientas, sobre todo cuando algo no les convence.

En cuanto Git salió, se extendió por la comunidad de desarrolladores y hoy es el sistema de control de versiones más usado del mundo.

Pero antes, ¿qué es un sistema de control de versiones o VCS? Pues una herramienta que va guardando los cambios del código a lo largo del tiempo, para que puedas volver a cualquier versión anterior. Todos hemos tenido carpetas con nombres tipo "proyecto_final_v2_DEFINITIVO" o "proyecto_final_v2_DEFINITIVO_AHORA_SI". Git existe justo para que no tengas que hacer eso.

![Meme proyecto final](/git-intro/tfg_meme_versiones.jpg)

¿Y alternativas? Las hay: **SVN** y **Mercurial** son las más conocidas. Git se convirtió en el estándar de la industria por su flexibilidad y su velocidad. La diferencia gorda con SVN es que SVN es **centralizado**, con un servidor que guarda todo el código, mientras que Git es **distribuido**: cada desarrollador tiene una copia completa del repositorio en su máquina. Por eso Git va más rápido y puedes trabajar sin conexión.

Con Mercurial me encontré un post que los compara de una forma que me gustó. Describe Git como MacGyver, flexible y hecho de piezas pequeñas que puedes combinar, y Mercurial como James Bond, elegante y rápido, pero más rígido. Si te interesa, aquí está el enlace: [Git vs Mercurial: Please Relax](https://importantshock.wordpress.com/2008/08/07/git-vs-mercurial/).

### Preguntas frecuentes

**¿Necesito saber programar para usar Git?**
No. Git es independiente del lenguaje. Puedes usarlo con proyectos de Python, JavaScript, Java, o incluso para gestionar documentos de texto. Lo único que necesitas es una terminal.

**¿Git y GitHub son lo mismo?**
No, para nada. Git es la herramienta que corre en tu ordenador. GitHub es una plataforma web donde puedes alojar tus repos. Es como la diferencia entre un documento de Word y Google Drive. Lo vemos más a fondo en el siguiente post.

**¿Solo se usa en proyectos grandes?**
Para nada. Yo lo uso hasta en proyectos pequeños personales. En cuanto tienes más de un archivo y piensas en "volver atrás", Git ya te sirve.

## 2. Los 3 estados de un archivo en Git

Cuando trabajamos con Git, los archivos que creamos y modificamos pueden estar en 3 estados:

1. **Working Directory**: Es el directorio donde trabajamos con los archivos.
2. **Staging Area**: Es el área donde preparamos los cambios que queremos guardar.
3. **Repository**: Es el repositorio donde guardamos los cambios de forma definitiva.

![Estados de Git](/git-intro/staging.png)

¿Y cómo pasamos de unos a otros?

Cuando creas un archivo nuevo o modificas uno existente, este se encuentra en el **Working Directory**. Para que Git lo tenga en cuenta, hay que añadirlo al **Staging Area** con el comando `git add`. Una vez que tenemos ahí todo lo que queremos guardar, hacemos un **commit** con `git commit`, y ese commit se guarda en el **Repository**.

En las siguientes secciones veremos cómo revertir cambios en cada uno de estos estados sin perder trabajo.

Para que se entienda fácil: es como preparar la maleta de viaje. Tienes la ropa en el suelo (Working Directory), la doblas y la metes en la maleta (Staging Area), y cierras la maleta (commit). Con esa imagen el flujo de Git se sigue mucho mejor.

### Preguntas frecuentes

**¿Por qué existe el Staging Area? ¿No podría hacer el commit directamente?**
Puede parecer un paso de más, pero el staging es lo que te da control fino sobre qué entra en cada commit. Imagina que has tocado 5 archivos pero solo quieres hacer commit de 2. Sin staging, tendrías que commitear todo o nada.

**He hecho `git add .` y me arrepiento, ¿cómo lo deshago?**
Con `git restore --staged .`. Esto saca todo del staging sin borrar los cambios que has hecho en los archivos. No pierdes nada.

## 3. Configuración inicial

```bash
# Configura tu nombre y correo (aparecerán en cada commit tuyo)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Ver toda tu configuración actual
git config --list
```

Vale, lo primero que hay que hacer antes de empezar con Git es decirle quién eres. El nombre y el correo quedan registrados en cada commit, y es lo que verá el resto de desarrolladores del proyecto.

Si ponemos `--global`, la configuración se aplica a todos los repositorios de Git que tengamos en el ordenador. Si no lo ponemos, solo vale para el repositorio actual. Eso viene bien si quieres usar, por ejemplo, un email distinto para tus proyectos personales y para los del trabajo.

Por defecto el editor de texto que usa Git es **Vim**, un editor de terminal con mucha fama y bastante complicado si no lo conoces. La pregunta de StackOverflow sobre cómo salir de Vim tiene millones de visitas por algo. Para cambiarlo a algo más amigable como VS Code, puedes usar este comando:

```bash
git config --global core.editor "code --wait"
```

Este editor se abrirá en una nueva ventana cuando Git lo necesite (por ejemplo al hacer `git commit` sin el `-m`) y tendrás que cerrar esa pestaña para que Git sepa que has terminado.

### Preguntas frecuentes

**¿Es obligatorio poner nombre y email?**
Técnicamente Git te deja hacer commits sin configurar el nombre, pero no queda bien en el historial y en algunos flujos de trabajo en equipo puede dar problemas. Es mejor hacerlo desde el primer momento.

**¿Y si me quedo pillado en Vim y no sé cómo salir?**
Escribe `:q!` y pulsa Enter. Si quieres guardar los cambios antes de salir, escribe `:wq`. Y si quieres evitar este momento de pánico, configura VS Code como editor con el comando que hemos visto arriba.

## 4. Empezar un proyecto: `git init` y `git clone`

```bash
# Opción A: Crear un nuevo repositorio desde cero
git init nombre-proyecto
cd nombre-proyecto

# Opción B: Descargar un repositorio existente de GitHub
git clone https://github.com/usuario/repositorio.git
```

Para empezar un proyecto con Git tenemos dos opciones:

1. **`git init`**: Crea un nuevo repositorio desde cero en tu máquina. Puedes hacerlo en una carpeta nueva o en una que ya tengas con código.
2. **`git clone`**: Descarga un repositorio existente desde un servidor remoto como GitHub. Es lo que harás la mayoría de las veces cuando te unes a un proyecto.

Las dos son válidas según la situación. Cuando hagas `git init`, Git creará una carpeta oculta llamada `.git` en tu proyecto. Ahí está todo el historial de cambios, la configuración del repositorio y la "magia" de Git. No tendrás que tocarla nunca, pero si la borras, pierdes el historial completo.

Por defecto el repositorio remoto al que apunta tu proyecto se llama **`origin`**. Es solo un alias, un apodo que Git le da a la URL del servidor remoto para que no tengas que escribirla entera cada vez.

### Preguntas frecuentes

**He hecho `git init` en la carpeta equivocada, ¿cómo lo deshago?**
Simplemente borra la carpeta `.git` que se ha creado: `rm -rf .git`. Eso elimina el repositorio sin tocar tus archivos. Pero ojo, si ya tenías commits, los perderás todos.

**¿Puedo clonar un repo privado?**
Sí, pero necesitas tener acceso. Lo más común es autenticarte con SSH o con un token de GitHub. Lo veremos en detalle en el siguiente post.

## 5. El `.gitignore`: lo que Git no debe ver

```bash
# Ejemplo de .gitignore
node_modules/
.env
*.log
dist/
```

Si hay un archivo que no puede faltar en un repositorio, ese es el `.gitignore`. Le dice a Git qué archivos no debe rastrear. Sin él es muy fácil cometer errores con consecuencias serias, como subir la carpeta `node_modules` (que puede pesar cientos de MB) o el archivo `.env` con tus contraseñas y claves API.

Para encontrar plantillas ya hechas puedes usar [gitignore.io](https://gitignore.io) o el [repositorio oficial de GitHub](https://github.com/github/gitignore). Si creas el repositorio directamente desde GitHub, también te da la opción de añadirlo automáticamente al crearlo.

Por lo general, los archivos que no queremos subir caen en estas categorías:

1. **Archivos de entorno y configuración sensible**: `.env`, `config.local.js`, archivos con contraseñas o claves API.
2. **Dependencias**: La carpeta `node_modules/`, `vendor/`, etc. Estas se instalan con el gestor de paquetes, no se suben.
3. **Archivos de logs**: Cualquier archivo `.log` generado en tiempo de ejecución.
4. **Archivos del sistema operativo**: `.DS_Store` (macOS), `Thumbs.db` (Windows), etc.
5. **Archivos de compilación o caché**: Las carpetas `dist/`, `build/`, `.cache/`, etc.

La regla de oro: **crea el `.gitignore` antes de hacer el primer commit**. Si añades algo que no debías después, arreglarlo cuesta mucho más.

### Preguntas frecuentes

**Ya subí el `.env` por error, ¿cómo lo elimino del historial?**
Lo primero: cambia las credenciales que estaban en ese archivo, porque ya son públicas. Después puedes usar `git rm --cached .env` para que Git deje de rastrearlo y añadirlo al `.gitignore`. Si quieres borrar el historial completo es más complicado y requiere comandos como `git filter-branch` o herramientas como `git-filter-repo`.

**¿Puedo ignorar un archivo que ya está siendo rastreado por Git?**
Añadirlo al `.gitignore` no es suficiente una vez que Git ya lo rastrea. Tienes que hacer primero `git rm --cached nombre-archivo` para que Git deje de seguirlo, y luego añadirlo al `.gitignore`.


## 6. El ciclo de trabajo diario

### 6.1 Ver el estado del repositorio

```bash
git status
```

`git status` es probablemente el comando que más veces vas a usar en tu vida con Git. Antes de hacer cualquier cosa conviene ejecutarlo para ver cómo están los archivos del repositorio. Te muestra qué archivos han sido modificados, cuáles están en el Staging Area y cuáles no está rastreando Git.

Los colores te dicen en qué estado está cada cosa:
- **Rojo**: El archivo ha sido modificado o creado pero no está en el Staging Area.
- **Verde**: El archivo está en el Staging Area y listo para hacer el commit.

![git status](/git-intro/git-status.png)

### 6.2 Añadir cambios al Staging

```bash
# Añadir un archivo concreto
git add archivo.txt

# Añadir todos los cambios
git add .

# Añadir partes de un archivo (modo interactivo)
git add -p archivo.txt
```

Una vez que hemos visto el estado del repositorio y queremos añadir los cambios al Staging Area, usamos `git add`. Hay varias opciones:

- `git add archivo.txt`: Añade un archivo concreto al Staging Area.
- `git add .`: Añade todos los archivos modificados al Staging Area. Cuidado con esto, puede que no quieras añadir todo.
- `git add -p archivo.txt`: Añade partes de un archivo de forma interactiva. Viene bien cuando has hecho varios cambios en un mismo archivo pero solo quieres commitear algunos.

En el día a día el más común es `git add .`, pero como digo, hay que mirar qué añadimos. Por eso importa tener bien configurado el `.gitignore`.

### 6.3 Hacer un commit

```bash
# Commit con mensaje corto
git commit -m "feat: añadir formulario de login"

# Abrir el editor para escribir un mensaje largo y detallado
git commit

# Commit rápido de cambios ya rastreados (salta el git add)
git commit -am "fix: corregir typo en README"

# Modificar el último commit (mensaje o añadir un archivo olvidado)
git commit --amend
```

Con los cambios en el Staging Area, toca hacer el commit. El commit guarda una foto del proyecto en ese momento en el repositorio. Para ello usamos `git commit -m "mensaje"`. El mensaje importa: dentro de tres meses no te vas a acordar de qué era eso de "cambios".

Cada commit tiene un identificador único llamado SHA, un hash de 40 caracteres. Es único para cada commit y te sirve para referenciarlo en otros comandos. Cuando haces `git log` puedes ver estos identificadores.

Para los mensajes te recomiendo la especificación de [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/). Son unas reglas sencillas que hacen el historial mucho más fácil de leer y de mantener. Por ejemplo:
- `feat:` para nuevas funcionalidades.
- `fix:` para correcciones de errores.
- `docs:` para cambios en la documentación.
- `chore:` para tareas de mantenimiento.
- `refactor:` para refactorizaciones.

Y el `commit --amend` te salva cuando se te ha olvidado añadir un archivo o te has equivocado en el mensaje. Modifica el último commit sin crear uno nuevo. Pero no lo uses si ya lo has subido al remoto: reescribes el historial y les complicas la vida a los demás desarrolladores.

### 6.4 Conectar con el remoto y subir cambios

```bash
# Ver a qué servidor remoto está conectado tu repo
git remote -v

# Subir cambios a la rama principal
git push origin main

# La primera vez que subes una rama nueva
git push -u origin mi-rama
```


Cuando queremos subir nuestros cambios al repositorio remoto (GitHub en la mayoría de los casos), usamos `git push`. Pero antes hay que comprobar que el repositorio local está conectado al remoto. Para eso está `git remote -v`, que nos muestra la URL del repositorio remoto.

El nombre `origin` es el que se le da por defecto al repositorio remoto. Puedes cambiarlo, pero por convenio se deja como `origin`. Cuando haces `git push origin main` le estás diciendo a Git: sube los cambios de la rama `main` al repositorio remoto llamado `origin`.

La primera vez que subes una rama nueva tienes que usar el flag `-u` para que Git sepa a qué rama del repositorio remoto tiene que apuntar. A partir de ahí, con solo poner `git push` ya sabe a dónde subir los cambios.

### 6.5 Descargar cambios del remoto

```bash
# Descargar Y mezclar cambios en tu rama actual (lo más común)
git pull

# Solo descargar sin mezclar (para inspeccionar antes)
git fetch

# Ver qué cambios trajo el fetch antes de mezclarlos
git diff origin/main
```

Cuando trabajamos en equipo es muy probable que otros hayan subido cambios al repositorio remoto. Para descargarlos usamos `git pull`, que se trae los cambios y los mezcla con nuestra rama local. Es el equivalente a hacer `git fetch` + `git merge` en un solo paso.

Por otro lado, `git fetch` solo descarga los cambios y no los mezcla. Viene bien cuando quieres ver qué han hecho otros antes de mezclarlo con lo tuyo. Una vez revisados los cambios puedes hacer `git merge` para integrarlos.

La regla de oro es: **siempre haz `git pull` antes de empezar a trabajar por la mañana**. Así te aseguras de tener el código actualizado y evitas conflictos innecesarios.

### Preguntas frecuentes

**He intentado hacer `git push` y me da error ¿por qué?**
Lo más probable es que alguien haya subido cambios al remoto y tu repo local esté desactualizado. Haz primero `git pull` para descargar y mezclar esos cambios, y luego intenta el push otra vez.

**¿Qué pasa si hago `git pull` y tengo cambios sin commitear?**
Git te avisará y no dejará hacer el pull hasta que guardes o descartes tus cambios. Tienes dos opciones: hacer un commit de lo que llevas, o usar `git stash` para guardarlo temporalmente y aplicarlo después del pull.

**¿Cuál es la diferencia real entre `git pull` y `git fetch`?**
`git fetch` solo descarga la información del remoto pero no toca tu código. `git pull` hace lo mismo pero además mezcla los cambios automáticamente. Si quieres revisar antes de mezclar, usa `git fetch` + `git diff origin/main`.

## 7. Ver el historial

```bash
# Historial básico
git log

# Historial compacto (el más útil)
git log --oneline

# Historial con árbol de ramas visual
git log --oneline --graph --all

# Ver los cambios de un commit concreto
git show abc1234

# Ver quién cambió cada línea de un archivo y cuándo
git blame archivo.txt
```


El historial de commits es una de las mejores cosas que te da Git. Ahí ves qué se ha cambiado en el repositorio a lo largo del tiempo, cuándo y quién. Se consulta con `git log`.

La salida de `git log` a pelo es un poco abrumadora al principio, porque muestra mucha información. Por eso viene bien el flag `--oneline`, que lo deja en una línea por commit. Y si además añadimos `--graph --all` vemos el árbol de ramas en la terminal, que queda bastante cool.

![git log](/git-intro/git-log.png)

`git show` nos enseña los cambios de un commit concreto. Solo hay que pasarle el SHA, por ejemplo `git show abc1234`.

Y `git blame` sirve para ver quién cambió cada línea de un archivo y en qué commit. Muy útil cuando quieres saber quién escribió una línea concreta y por qué está así (y a quién preguntar).

### Preguntas frecuentes

**El `git log` me muestra demasiada información, ¿cómo lo filtro?**
Puedes filtrar por autor (`--author="Nombre"`), por fecha (`--since="2 weeks ago"`), o buscar por mensaje (`--grep="fix"`). Por ejemplo: `git log --oneline --author="Raul" --since="1 month ago"`.

**¿Cómo vuelvo al código de un commit anterior sin perder lo que tengo ahora?**
No uses `git checkout` a ciegas. Lo más seguro es crear una rama nueva desde ese commit: `git switch -c rama-recuperacion abc1234`. Así ves cómo estaba el código en ese punto sin tocar tu rama actual.

## 8. Comparar cambios con `git diff`

```bash
# Ver cambios que NO están en staging aún
git diff

# Ver cambios que YA están en staging
git diff --staged

# Comparar dos commits
git diff abc1234 def5678

# Comparar con la rama main
git diff main
```


Con `git diff` vemos los cambios que hemos hecho en los archivos. La salida confunde un poco al principio, pero una vez que te acostumbras es muy útil:
- Las líneas en **rojo** son las que han sido eliminadas.
- Las líneas en **verde** son las que han sido añadidas.

La diferencia entre `git diff` y `git diff --staged` es que el primero muestra los cambios del Working Directory y el segundo los que ya están en el Staging Area.

Un truco: VS Code y muchos otros editores ya te enseñan esto de forma visual, con colores y marcadores en el gutter. Si usas VS Code, la extensión **GitLens** te da mucha más información del historial directamente en el editor.

### Preguntas frecuentes

**¿git diff no me muestra nada, por qué?**
Si acabas de hacer `git add`, los cambios ya están en staging y `git diff` (sin flags) no muestra nada. Usa `git diff --staged` para ver lo que tienes en el área de preparación.

**¿Cómo comparo mi rama con `main` antes de hacer el merge?**
Con `git diff main..mi-rama`. Te muestra exactamente qué has cambiado tú respecto a `main` antes de fusionar, muy útil para una revisión rápida.

## 9. Deshacer cosas sin pánico

### 9.1 Guardar cambios temporalmente

```bash
# Guardar cambios sin commitear para cambiar de tarea
git stash

# Recuperar los cambios guardados
git stash pop

# Ver la lista de cosas guardadas
git stash list
```


Estás a medias de una tarea y de repente te piden que arregles un bug urgente en otra rama. No quieres commitear a medias. Con `git stash` guardas lo que llevas en una pila temporal, cambias de rama, arreglas el bug y, cuando vuelves, recuperas todo con `git stash pop`. Es como pausar la partida y retomarla más tarde.

### 9.2 Revertir cambios

```bash
# Descartar cambios de un archivo en working directory
git restore archivo.txt

# Sacar un archivo del staging (sin borrar los cambios)
git restore --staged archivo.txt

# Decirle a Git que deje de rastrear un archivo (sin borrarlo del disco)
git rm --cached archivo.txt
```

Esta es la sección que más miedo da al principio, porque cuando empiezas a usar Git el miedo a hacer algo mal y perder trabajo es real. Pero tranquilo, Git tiene mecanismos para deshacer casi cualquier cosa.

El comando más seguro para deshacer cambios es `git restore`. Descarta los cambios de un archivo del Working Directory y no toca el historial de commits, pero ojo: lo que descartas en el archivo no vuelve. Si lo que quieres es sacar un archivo del Staging Area sin borrar los cambios, usa `git restore --staged`. Y si lo que necesitas es que Git deje de rastrear un archivo sin borrarlo del disco (muy útil cuando te has olvidado de añadirlo al `.gitignore`), usa `git rm --cached`.

### Preguntas frecuentes

**He hecho un commit que no debería, ¿cómo lo deshago?**
Dependiendo de lo que quieras:
- Si el commit no lo has pusheado aún: `git reset --soft HEAD~1` deshace el commit pero guarda los cambios en staging.
- Si quieres deshacer el commit Y los cambios: `git reset --hard HEAD~1`. Pero cuidado, esto sí borra los cambios del archivo.
- Si ya lo has pusheado y no quieres reescribir el historial: usa `git revert HEAD`, que crea un nuevo commit que deshace los cambios del anterior.

**¿git restore borra mis cambios para siempre?**
Sí, `git restore archivo.txt` descarta los cambios no commiteados de ese archivo y no hay vuelta atrás. Por eso siempre es buena idea hacer un `git status` antes para ver exactamente qué vas a descartar.

## 10. Ramas: trabajar en paralelo

### 10.1 Crear y moverse entre ramas

```bash
# Ver todas las ramas locales
git branch

# Crear una rama nueva
git branch mi-funcionalidad

# Moverse a una rama (el comando moderno)
git switch mi-funcionalidad

# Crear y moverse a la vez
git switch -c mi-funcionalidad

# Borrar una rama (solo si ya está mergeada)
git branch -d mi-funcionalidad

# Borrar una rama a la fuerza
git branch -D mi-funcionalidad
```


Las ramas son uno de los conceptos más importantes de Git. Una rama es una línea de desarrollo independiente que te deja trabajar en una funcionalidad sin tocar el código principal. En equipo, la regla es **nunca trabajar directamente en `main`**.

El flujo de trabajo más común es:
- `main`: La rama principal. Siempre debe estar en estado funcional y lista para producción.
- `develop`: La rama de integración donde se unen todas las funcionalidades antes de ir a `main`.
- `feature/nombre`: La rama donde trabajas en una funcionalidad concreta.

El comando moderno para cambiar de rama es `git switch`. Se entiende mejor que el clásico `git checkout -b` que verás en muchos tutoriales antiguos. Los dos funcionan igual, pero te recomiendo acostumbrarte al nuevo.

![git branch](/git-intro/git-branch.png)

### 10.2 Fusionar ramas con `git merge`

```bash
# Situación: quieres fusionar "mi-funcionalidad" en "main"
git switch main
git merge mi-funcionalidad
```

Cuando hemos terminado de trabajar en una rama y queremos integrar los cambios en `main`, usamos `git merge`. Primero nos cambiamos a la rama de destino (en este caso `main`) y luego hacemos el merge de la rama que queremos integrar.

Hay dos tipos de merge:
- **Fast-forward**: Ocurre cuando la rama que se quiere integrar está directamente adelante de la rama destino, sin commits divergentes. Git mueve el puntero hacia adelante y no crea un commit de merge.
- **Merge commit**: Ocurre cuando hay commits divergentes entre las dos ramas. Git crea un commit nuevo que une los dos historiales.

Y aquí es donde aparece el temido **conflicto de merge**. Un conflicto ocurre cuando dos ramas han modificado la misma línea del mismo archivo. Git no sabe cuál de los dos cambios es el correcto y te lo indica en el archivo con estas marcas:

```
<<<<<<< HEAD
Esto es lo que hay en tu rama actual
=======
Esto es lo que hay en la rama que quieres integrar
>>>>>>> feature/nueva-funcionalidad
```

Para resolverlo tienes que abrir el archivo, elegir con qué versión te quedas (o combinar las dos), borrar las marcas que ha puesto Git y hacer un `git add` + `git commit`. No es tan complicado como parece una vez que lo haces un par de veces.

![conflicto merge](/git-intro/git-conflict.png)

### Preguntas frecuentes

**He hecho merge y me he cargado código, ¿cómo lo deshago?**
Si el merge ya tiene su commit, puedes revertirlo con `git revert -m 1 HEAD`. Si fue un fast-forward y aún no lo has pusheado, puedes usar `git reset --hard HEAD~1` para volver al estado anterior.

**¿Cuándo conviene usar `--no-ff` en el merge?**
Cuando te interesa que el historial deje constancia de que una funcionalidad vino de una rama separada. Si haces un fast-forward, los commits de la feature se mezclan con `main` y pierdes el contexto. Con `--no-ff` queda claro qué commits pertenecen a qué funcionalidad.

**El conflicto parece muy grande, ¿por dónde empiezo?**
Usa VS Code. Cuando abres un archivo con conflicto, te muestra los dos cambios en colores y botones para aceptar uno, el otro o los dos. Es mucho más cómodo que editar los `<<<<` a mano en la terminal.

## 11. Intro a GitHub (→ ver post completo de GitHub)

```bash
# Conectar tu repo local a uno de GitHub
git remote add origin https://github.com/tu-usuario/tu-repo.git

# Subir el código por primera vez
git push -u origin main
```


Git y GitHub son dos cosas distintas aunque mucha gente los confunda. **Git** es la herramienta de control de versiones que corre en tu ordenador. **GitHub** es la plataforma web donde alojas tus repositorios y colaboras con otros desarrolladores.

Para conectar tu repositorio local con GitHub tienes que:
1. Crear un repositorio en GitHub (sin inicializarlo con README para evitar conflictos).
2. Copiar la URL del repositorio.
3. Conectarlo con tu repositorio local con `git remote add origin URL`.
4. Subir el código con `git push -u origin main`.

En el siguiente post veremos GitHub en profundidad: Pull Requests, Issues, GitHub Actions, etc.

### Preguntas frecuentes

**¿GitHub es de pago?**
Tiene plan gratuito que cubre perfectamente lo que necesitas para empezar: repos públicos y privados ilimitados, y colaboración con otros desarrolladores. Los planes de pago añaden cosas como más minutos de CI/CD o funcionalidades de empresa.

**¿Puedo usar otro servicio que no sea GitHub?**
Claro. Existen alternativas como **GitLab** o **Bitbucket**. En esencia funcionan igual porque todos se basan en Git. La diferencia son las funcionalidades extra de cada uno. GitHub es el más popular en proyectos open source, pero GitLab tiene opciones muy buenas para auto-hospedar la plataforma.

## 12. Buenas prácticas y convenciones

Ya que hemos explicado los comandos, aprovecho para darte unos consejos que te ahorrarán muchos dolores de cabeza:

- **Commits pequeños y descriptivos**: Un commit es una unidad lógica de trabajo. Evita los commits de "arreglos varios" o "cambios" a secas.
- **Usa Conventional Commits**: Como hemos visto antes, usar `feat:`, `fix:`, `docs:` etc. hace el historial mucho más legible.
- **Nunca subas credenciales**: Ni tokens, ni claves API, ni el `.env`. Aunque el repo sea privado, mejor no acostumbrarse.
- **`git pull` por la mañana**: Antes de empezar a trabajar, asegúrate de tener el código actualizado.
- **Usa ramas para todo**: `main` debe estar siempre en un estado funcional. Todo el desarrollo se hace en ramas separadas.
- **Revisa antes de añadir**: No hagas `git add .` a ciegas. Haz primero un `git status` para ver qué estás añadiendo.

### Preguntas frecuentes

**Nuestro equipo no usa Conventional Commits, ¿importa?**
No es obligatorio, pero sí que notaréis la diferencia cuando el proyecto lleve meses y el historial empiece a importar. Al menos poneos de acuerdo en una convención interna, la que sea, con tal de que todo el equipo la siga.

**¿Cuántos commits al día es lo normal?**
Depende del trabajo, pero yo prefiero hacer commits pequeños y frecuentes. No hay un número mágico. Lo que importa es que cada commit represente una unidad lógica de trabajo, no un volcado de todo lo que has hecho en 3 horas.

## 13. Trucos avanzados y parámetros pro

Aquí es donde nos ponemos serios. Si has llegado hasta aquí y has entendido lo anterior, estos comandos y flags te van a resultar útiles en situaciones concretas. No son del día a día, pero cuando los necesitas, los necesitas.

### Flags útiles en comandos que ya conoces

```bash
# Ver solo los nombres de archivos modificados en un commit (sin el diff completo)
git show --name-only abc1234

# git log con fecha relativa y autor
git log --oneline --format="%h %ad %s" --date=relative

# Merge sin fast-forward: fuerza la creación de un commit de merge aunque no sea necesario
# Útil para mantener el historial de la rama visible
git merge --no-ff feature/mi-rama

# Merge con squash: aplana todos los commits de la rama en uno solo
# Muy limpio para pull requests pequeños
git merge --squash feature/mi-rama

# Stash solo de los archivos en staging (sin los que no has añadido)
git stash --staged

# Ver el diff de un archivo concreto entre dos ramas
git diff main feature/mi-rama -- archivo.py

# git blame con rango de líneas
git blame -L 10,25 archivo.py
```

### `git cherry-pick`: coger un commit concreto de otra rama

`git cherry-pick` es de esos comandos que cuando los descubres dices "¿dónde has estado toda mi vida?". Te deja copiar un commit concreto de cualquier rama y aplicarlo a la rama en la que estás, sin hacer un merge completo.

```bash
# Copiar un commit concreto a tu rama actual
git cherry-pick abc1234

# Cherry-pick de varios commits a la vez
git cherry-pick abc1234 def5678

# Cherry-pick sin crear el commit automáticamente (deja los cambios en staging)
git cherry-pick --no-commit abc1234
```

Cuándo usarlo: imagina que tienes una rama `feature/x` con 10 commits, pero solo quieres traer uno de ellos a `main` (por ejemplo, un arreglo de bug urgente). En vez de mergear la rama entera, haces cherry-pick solo del commit que te interesa.

### `git restore --source`: recuperar un archivo desde otra rama o commit

Esta es una joya que poca gente conoce. En lugar de copiar un archivo a mano de una rama a otra, puedes pedirle a Git que lo recupere directamente:

```bash
# Recuperar un archivo tal como está en otra rama
git restore --source=feature/nueva-funcionalidad utils.py

# Recuperar un archivo tal como estaba en un commit concreto
git restore --source=abc1234 utils.py

# Recuperar TODOS los archivos tal como estaban en un commit (sin mover HEAD)
git restore --source=abc1234 .
```

Viene muy bien cuando has borrado algo por error en tu rama y sabes que en otra está bien. En vez de hacer un merge o un cherry-pick, recuperas solo el archivo que necesitas.

### `git checkout <hash> -- .`: viajar a un punto del historial sin perder la rama

La sintaxis `git checkout <hash> -- .` copia el estado de todos los archivos de ese commit al Working Directory y al staging, pero **sin mover tu HEAD ni cambiar de rama**. Viajas al pasado para ver o recuperar archivos y sigues en tu rama actual:

```bash
# Recuperar el estado de todos los archivos como estaban en ese commit
git checkout abc1234 -- .

# Recuperar solo un archivo concreto de ese commit
git checkout abc1234 -- src/utils/helpers.py
```

La diferencia con `git restore --source` es sobre todo la sintaxis: `git checkout` es el comando clásico y `git restore --source` la versión moderna y más explícita que recomienda Git desde la versión 2.23. Los dos hacen lo mismo.

> **Ojo**: después de hacer esto, tus archivos aparecerán en staging con los cambios del commit. Haz un `git status` para ver qué ha cambiado y decide si quieres hacer commit de ello o no.

### Bonus: comandos útiles que no hemos mencionado

```bash
# Ver un resumen de cuántas líneas has añadido/borrado por archivo
git diff --stat

# Buscar en qué commit se introdujo una cadena de texto concreta
git log -S "nombre_de_funcion" --oneline

# Ver el historial de UNA función concreta en un archivo
git log -L :nombre_funcion:archivo.py

# Deshacer el último commit pero mantener los cambios en staging
git reset --soft HEAD~1

# Limpiar archivos no rastreados del Working Directory (¡usa con cuidado!)
git clean -fd
```

## 14. Cheat Sheet: todos los comandos de un vistazo

| Comando | ¿Para qué sirve? |
|---|---|
| `git config --global` | Configurar nombre y email |
| `git init` | Crear un repositorio nuevo |
| `git clone <url>` | Descargar un repositorio |
| `git status` | Ver el estado del repo |
| `git add <archivo>` | Añadir al staging |
| `git add .` | Añadir todo al staging |
| `git commit -m "..."` | Hacer un commit |
| `git commit --amend` | Modificar el último commit |
| `git push` | Subir cambios al remoto |
| `git pull` | Bajar y mezclar cambios |
| `git fetch` | Solo bajar (sin mezclar) |
| `git log --oneline` | Ver historial compacto |
| `git log --oneline --graph --all` | Ver árbol de ramas |
| `git show <sha>` | Ver detalle de un commit |
| `git diff` | Ver cambios sin staging |
| `git blame <archivo>` | Ver quién cambió cada línea |
| `git stash` | Guardar cambios temporalmente |
| `git stash pop` | Recuperar los cambios guardados |
| `git restore <archivo>` | Descartar cambios locales |
| `git restore --staged` | Sacar del staging |
| `git rm --cached` | Dejar de rastrear un archivo |
| `git branch` | Listar ramas |
| `git switch -c <rama>` | Crear y cambiar a una rama |
| `git merge <rama>` | Fusionar una rama |
| `git branch -d <rama>` | Borrar una rama |
| `git remote -v` | Ver servidores remotos |

## 14. Conclusión y recursos


Con esto ya tienes una base para defenderte con Git. Lo importante es practicar: crea tu propio repositorio y ponte a hacer commits, ramas y merges. Al principio parece que hay que recordar un montón de comandos, pero con el tiempo salen solos.

En el siguiente post veremos GitHub en profundidad: ¿Pull Requests? ¿Issues? ¿GitHub Actions? Todo eso y más.

Aquí te dejo algunos recursos que me han parecido muy útiles:
- [Pro Git](https://git-scm.com/book/es/v2): El libro oficial de Git, gratuito y en español. Muy completo.
- [Learn Git Branching](https://learngitbranching.js.org): Una web interactiva para aprender las ramas de forma visual. Muy recomendable para entender el concepto de merge y rebase.
- [Oh Shit, Git!](https://ohshitgit.com/es): Una web con soluciones a los errores más comunes de Git contados con humor. Imprescindible tenerla a mano.
