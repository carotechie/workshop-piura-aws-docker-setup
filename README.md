# 🐳 Workshop Piura — Parte 1: Del código al contenedor

> **AWS User Group Piura** · Speaker: Carolina Herrera Monteza
> 🇬🇧 [English version](README.en.md)

En esta primera parte vas a:

1. Preparar tu laptop (Git, GitHub, VS Code, Docker, AWS CLI).
2. Conectarte a AWS con el usuario que el organizador preparó para ti.
3. Construir tu **primera imagen Docker** con el juego **Corre Piura 🌊** y ejecutarla en un contenedor.

> 💡 **¿Quieres tu propia cuenta de AWS?** El organizador ya preparó una cuenta compartida para el workshop — no necesitas crear la tuya para participar. Si después del evento quieres seguir explorando AWS con tu propia cuenta y créditos gratis, sigue la guía [Crear tu cuenta de AWS](crea-tu-cuenta.md).

Al terminar, tu juego estará corriendo en tu laptop y estarás listo para la [Parte 2: Del contenedor a la nube (ECR + ECS)](../workshop-ecs/README.md).

---

## 🗺️ ¿Qué vamos a construir en las dos partes?

Antes de instalar nada, aquí está el panorama completo de lo que vas a tener al terminar ambas partes del workshop:

```
PARTE 1 — Tu laptop                    PARTE 2 — AWS · us-east-2 (Ohio)
─────────────────────────────          ──────────────────────────────────────────
                                       ┌──────────────────────────────────────┐
  📄 Código fuente                     │                                      │
  (Node.js + Express)                  │  ┌──────────┐    ┌────────────────┐  │
       │                               │  │  Amazon  │    │ Amazon ECS     │  │
       │ docker build                  │  │   ECR    │───▶│ + Fargate      │  │
       ▼                               │  │          │    │                │  │
  🖼️  Imagen Docker    docker push ──▶ │  │ corre-   │    │ corre-piura:v1 │  │
  corre-piura:v1                       │  │ piura-   │    │ IP :3000       │  │
                                       │  │ username │    └───────┬────────┘  │
  📦 Contenedor local                  │  └──────────┘            │ logs      │
  localhost:8080                       │                           ▼           │
       │                               │              ┌───────────────────┐   │
       │ ¡ya funciona!                 │              │ Amazon CloudWatch │   │
       ▼                               │              │ /ecs/corre-piura  │   │
  🌐 http://localhost:8080             │              │ -username         │   │
                                       │              └───────────────────┘   │
                                       └──────────────────────────────────────┘
                                                        ▲
                                              🧑‍💻 http://<IP>:3000
```

**Región:** todo el trabajo en AWS ocurre en **US East (Ohio) `us-east-2`**. Esta región es la que la nueva experiencia de AWS asigna a cuentas creadas desde Perú, y es donde están los servicios que usaremos: ECR, ECS Fargate y CloudWatch.

**¿Por qué `us-east-2`?** Es una de las regiones más completas de AWS, con todos los servicios que necesita el workshop, y tiene precios bajos. Al crear tu cuenta con la nueva experiencia desde Perú, AWS la asigna automáticamente.

```mermaid
flowchart LR
    subgraph PARTE1["🖥️ Parte 1 — Tu laptop"]
        CODE["📄 Código fuente\nNode.js + Express"]
        IMG["🖼️ Imagen Docker\ncorre-piura:v1"]
        CNT["📦 Contenedor local\nlocalhost:8080"]
        CODE -->|docker build| IMG
        IMG  -->|docker run| CNT
    end

    subgraph PARTE2["☁️ Parte 2 — AWS us-east-2 (Ohio)"]
        ECR["🗄️ Amazon ECR\ncorre-piura-username"]
        FARGATE["📦 ECS Fargate\ncorre-piura:v1\nIP pública :3000"]
        CW["📊 CloudWatch\nlogs y métricas"]
        ECR -->|docker pull| FARGATE
        FARGATE -->|logs| CW
    end

    IMG -->|docker push| ECR
    PLAYER["🧑‍💻 Jugadores"] -->|http://IP:3000| FARGATE
```

> 💡 En la **Parte 1** no tocas AWS — solo instalas herramientas y corres el contenedor en tu laptop. En la **Parte 2** es cuando llevas todo a la nube.

---

## 📑 Contenido

- [0. Antes de empezar](#0-antes-de-empezar)
- [1. Prerrequisitos (instalaciones)](#1-prerrequisitos-instalaciones)
  - [1.1 Navegador](#11-navegador)
  - [1.2 Git](#12-git)
  - [1.3 Cuenta de GitHub](#13-cuenta-de-github)
  - [1.4 Visual Studio Code](#14-visual-studio-code)
  - [1.5 Docker Desktop / Docker Engine](#15-docker-desktop--docker-engine)
  - [1.6 AWS CLI v2](#16-aws-cli-v2)
  - [1.7 Checklist final](#17-checklist-final)
- [2. Conectarte a AWS](#2-conectarte-a-aws)
- [3. Docker: conceptos básicos](#3-docker-conceptos-básicos)
- [4. Manos a la obra: tu primera imagen](#4-manos-a-la-obra-tu-primera-imagen)
- [5. Administrar contenedores](#5-administrar-contenedores)
- [6. ¿Quieres cambiar el juego? Usa Kiro](#6-quieres-cambiar-el-juego-usa-kiro)
- [7. Limpieza](#7-limpieza)
- [8. Trucos para la consola de AWS](#8-trucos-para-la-consola-de-aws)
- [9. Solución de problemas](#9-solución-de-problemas)

---

## 0. Antes de empezar

| Necesitas | Detalle |
|---|---|
| 💻 Laptop | Personal, con cargador y **permisos de administrador** para instalar programas |
| 📧 Correo nuevo | Un correo que **nunca** se haya usado para una cuenta de AWS (requisito para el Free plan y los créditos) |
| 📱 Celular | Para recibir códigos de verificación |
| 💳 Tarjeta (posible) | En *algunos* casos AWS la pide para verificar tu identidad (retiene USD 1 de forma temporal, sin cobrarte mientras sigas en el Free plan) |

> 💡 **Usuarios de Windows:** en este workshop todos los comandos se escriben en **Git Bash** (se instala junto con Git en el paso 1.2). Así usamos los mismos comandos en Windows, macOS y Linux.

---

## 1. Prerrequisitos (instalaciones)

> ⏱️ Haz esta sección **antes** del workshop. Las descargas pesan bastante y el wifi del evento es compartido.

### 1.1 Navegador

Usa **Chrome, Firefox o Edge** en su versión más reciente.

### 1.2 Git

Git es el sistema de control de versiones que usaremos para descargar el código del workshop.

**Windows**

1. Descarga el instalador desde <https://git-scm.com/download/win>.
2. Ejecútalo y deja las opciones por defecto. Asegúrate de que esté marcada la opción **Git Bash Here**.
3. Abre **Git Bash** desde el menú Inicio.

![Instalador de Git en Windows](images/setup-01-git-windows.png)
<!-- TODO imagen: instalador de Git en Windows con la opción "Git Bash Here" marcada -->

**macOS**

```bash
xcode-select --install   # instala Git junto con las herramientas de desarrollo de Apple
```

o, si usas [Homebrew](https://brew.sh): `brew install git`

**Linux (Ubuntu/Debian)**

```bash
sudo apt update && sudo apt install -y git
```

**✅ Verifica:**

```bash
git --version
# git version 2.x.x
```

Configura tu nombre y correo — usa exactamente el nombre y correo de tu cuenta de GitHub (los puedes ver en <https://github.com/settings/profile>):

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

### 1.3 Cuenta de GitHub

1. Entra a <https://github.com/signup>.
2. Ingresa tu correo, crea una contraseña y elige un nombre de usuario.
3. Verifica tu correo con el código que te llega.
4. (Recomendado) Activa la autenticación en dos pasos: **Settings → Password and authentication → Two-factor authentication**.

![Registro en GitHub](images/setup-02-github-signup.png)
<!-- TODO imagen: pantalla de registro de github.com/signup -->

### 1.4 Visual Studio Code

1. Descárgalo desde <https://code.visualstudio.com/>.
2. Instálalo con las opciones por defecto. En Windows, marca **"Add to PATH"** y **"Open with Code"**.
3. (Recomendado) Instala estas extensiones desde la pestaña Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`):
   - **Container Tools** (o **Docker**) de Microsoft
   - **AWS Toolkit** de Amazon Web Services

![Extensiones recomendadas en VS Code](images/setup-03-vscode-extensions.png)
<!-- TODO imagen: VS Code con las extensiones Docker/Container Tools y AWS Toolkit instaladas -->

### 1.5 Docker Desktop / Docker Engine

**Windows 10/11**

1. Verifica que la **virtualización** esté activada: abre el *Administrador de tareas → Rendimiento → CPU* y revisa que diga **"Virtualización: Habilitado"**. Si no lo está, actívala en la BIOS/UEFI.
2. Abre **PowerShell como administrador** e instala WSL 2:
   ```powershell
   wsl --install
   ```
   Reinicia la laptop si te lo pide.
3. Descarga **Docker Desktop** desde <https://www.docker.com/products/docker-desktop/> e instálalo dejando marcada la opción **"Use WSL 2 instead of Hyper-V"**.
4. Abre Docker Desktop y acepta los términos. Espera a que el ícono de la ballena diga **"Engine running"**.

**macOS**

1. Descarga Docker Desktop desde <https://www.docker.com/products/docker-desktop/> y elige **Apple Silicon** (M1/M2/M3/M4) o **Intel** según tu Mac ( → *Acerca de esta Mac*).
2. Arrastra **Docker.app** a *Aplicaciones* y ábrelo.
3. Con Homebrew también puedes usar: `brew install --cask docker`.

**Linux (Ubuntu)**

Sigue la guía oficial: <https://docs.docker.com/engine/install/ubuntu/>. Después agrega tu usuario al grupo `docker` para no tener que usar `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

![Docker Desktop funcionando](images/setup-04-docker-desktop-running.png)
<!-- TODO imagen: Docker Desktop abierto mostrando "Engine running" -->

**✅ Verifica:**

```bash
docker --version
docker run --rm hello-world
```

Si ves el mensaje **"Hello from Docker!"**, ¡Docker funciona! 🎉

### 🛠️ Windows: Docker Desktop no arranca (ya ejecuté lo que Docker me indicó)

Haz estos pasos **en orden** y prueba Docker después de cada uno. Todos los comandos se escriben en **PowerShell como administrador** (clic derecho en el menú Inicio → *Terminal (Administrador)*).

**Paso 1 — Revisa tu versión de Windows y de WSL**

```powershell
winver
wsl --status
wsl --version
```

Necesitas **Windows 10 versión 2004 (compilación 19041) o superior**, o Windows 11. Si `wsl` dice que no se reconoce el comando, salta al paso 2.

**Paso 2 — Activa las dos funciones de Windows que Docker necesita**

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

**Reinicia la laptop** (este reinicio es obligatorio, aunque Windows no lo pida).

**Paso 3 — Actualiza WSL y fija la versión 2**

```powershell
wsl --update
wsl --set-default-version 2
wsl --shutdown
```

**Paso 4 — Vuelve a abrir Docker Desktop**

Ciérralo del todo (ícono de la ballena junto al reloj → clic derecho → **Quit Docker Desktop**), ábrelo de nuevo con clic derecho → **Ejecutar como administrador** y espera a que diga **"Engine running"** (puede tardar 1–2 minutos la primera vez).

**Paso 5 — Comprueba**

```powershell
docker version
docker run --rm hello-world
```

**Si sigue fallando, mira qué error muestra:**

| Mensaje | Qué hacer |
|---|---|
| `Virtualization support not detected` / `Hardware assisted virtualization ... disabled` | La virtualización está apagada en la BIOS. Reinicia, entra a la BIOS/UEFI (suele ser **F2**, **F10**, **Supr** o **Esc**) y activa **Intel VT-x / Virtualization Technology** o **AMD SVM / SVM Mode**. |
| `WSL 2 installation is incomplete` / `wsl.exe --update` | Repite los pasos 2 y 3 y reinicia. |
| `Docker Desktop starting...` y nunca termina | `wsl --shutdown`, cierra Docker Desktop y ábrelo como administrador. |
| `error during connect ... dockerDesktopLinuxEngine` | Docker está cerrado: ábrelo y espera a **Engine running**. Luego ejecuta `docker context use desktop-linux`. |
| Tu Windows es **Home** y quieres usar Hyper-V | Hyper-V no existe en Home: usa WSL 2 (pasos 2 y 3). En Windows **Pro**, también puedes activarlo con `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All` y reiniciar. |
| Tu laptop es de la empresa y no tienes permisos de administrador | Pide apoyo al organizador. Mientras tanto, junto a un compañero puedes seguir la Parte 2 con la imagen que construya su laptop. |

**Último recurso (borra las imágenes y contenedores locales de Docker, no tus archivos):** abre Docker Desktop → ícono de bug 🐞 **Troubleshoot** → **Clean / Purge data**, o desde PowerShell: `wsl --unregister docker-desktop` y vuelve a abrir Docker Desktop.

> 💡 **Docker Desktop y licencias:** es gratis para uso personal, educativo y para empresas pequeñas. Revisa los términos en docker.com si lo usarás en una empresa grande.

### 1.6 AWS CLI v2

**Windows**

1. Descarga y ejecuta el instalador MSI: <https://awscli.amazonaws.com/AWSCLIV2.msi>.
2. Cierra y vuelve a abrir Git Bash.

**macOS**

1. Descarga y ejecuta el instalador PKG: <https://awscli.amazonaws.com/AWSCLIV2.pkg>.

**Linux**

```bash
# x86_64 (Intel/AMD)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
# ARM (aarch64): usa https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip
unzip awscliv2.zip
sudo ./aws/install
```

**✅ Verifica:**

```bash
aws --version
# aws-cli/2.x.x ...
```

> ⚠️ Debe decir **aws-cli/2**. Si dice `aws-cli/1`, desinstala la versión 1 e instala la 2.

### 1.7 Checklist final

Ejecuta estos comandos. Todos deben responder sin errores:

```bash
git --version
docker --version
docker run --rm hello-world
aws --version
code --version
```

- [ ] Git instalado
- [ ] Cuenta de GitHub creada
- [ ] VS Code instalado
- [ ] Docker funcionando (`hello-world` OK)
- [ ] AWS CLI v2 instalado

---

## 2. Conectarte a AWS

El organizador del workshop creó un usuario IAM para ti. No necesitas crear una cuenta — solo iniciar sesión.

> 💡 Si después del evento quieres tu propia cuenta de AWS con créditos gratis, sigue la guía [Crear tu cuenta de AWS](crea-tu-cuenta.md).

### 2.1 Datos que recibirás del organizador

| Dato | Ejemplo |
|---|---|
| URL de la consola | `https://564102503701.signin.aws.amazon.com/console` |
| Usuario | `cherrera` |
| Contraseña temporal | (te la darán en el evento) |

### 2.2 Verificar acceso a la consola web

1. Entra a la URL que te dio el organizador.
2. Escribe tu usuario y contraseña.
3. AWS te pedirá cambiar la contraseña — elige una que recuerdes.
4. En la esquina superior derecha verifica que diga **Ohio**.

### 2.3 Configurar la AWS CLI con `aws login`

En lugar de access keys, usamos `aws login` — credenciales temporales que se renuevan automáticamente y nunca se guardan en un archivo de texto.

```bash
aws login --profile workshop
```

Esto abre el navegador. Ingresa con el mismo usuario y contraseña del paso anterior. Cuando el navegador diga "Login successful", vuelve a la terminal.

> 🔐 **¿Por qué `aws login` en vez de access keys?** Las access keys son credenciales permanentes que pueden filtrarse si se suben a GitHub por error. Con `aws login` las credenciales duran horas, no para siempre — si alguien las obtiene, expiran solas.

**✅ Verifica:**

```bash
aws sts get-caller-identity --profile workshop
```

```json
{
    "UserId": "AIDA...",
    "Account": "564102503701",
    "Arn": "arn:aws:iam::564102503701:user/cherrera"
}
```

Configura la región y deja `workshop` como perfil activo en tu terminal:

```bash
aws configure set region us-east-2 --profile workshop
aws configure set output json --profile workshop
export AWS_PROFILE=workshop
```

> 💡 Con `AWS_PROFILE` definido, ya no necesitas escribir `--profile` en cada comando. **Si cierras la terminal, vuelve a ejecutar** `export AWS_PROFILE=workshop`. Si pasan horas y la sesión expira, repite `aws login --profile workshop`.

**✅ Verifica la región:**

```bash
aws configure get region --profile workshop
# us-east-2
```

---

## 3. Docker: conceptos básicos

### 😩 "It works on my machine"
: conceptos básicos

### 😩 "It works on my machine"

Tu app funciona en tu laptop, pero en la de tu compañero falla: otra versión de Node, otra librería u otro sistema operativo. **Los contenedores empaquetan la app junto con todo lo que necesita**, y por eso corre igual en cualquier lugar.

### Imagen vs. contenedor

| | 🖼️ Imagen | 📦 Contenedor |
|---|---|---|
| ¿Qué es? | Plantilla **de solo lectura** con tu app y sus dependencias | Una **instancia en ejecución** de una imagen |
| Analogía | 📜 La **receta** de un seco de chabelo | 🍽️ El **plato** servido (puedes servir muchos con la misma receta) |
| Analogía dev | Una **clase** | Un **objeto** |
| Se crea con | `docker build` | `docker run` |
| Se lista con | `docker images` | `docker ps` |

### Dockerfile

Es un archivo de texto con las **instrucciones** para construir una imagen. Cada instrucción crea una **capa**, y Docker guarda esas capas en **caché** para que los siguientes builds sean más rápidos.

| Instrucción | Qué hace |
|---|---|
| `FROM` | Imagen base de la que partimos |
| `WORKDIR` | Carpeta de trabajo dentro del contenedor |
| `COPY` | Copia archivos de tu laptop a la imagen |
| `RUN` | Ejecuta un comando **durante el build** (por ejemplo, instalar dependencias) |
| `ENV` | Define variables de entorno |
| `EXPOSE` | Documenta el puerto en el que escucha la app |
| `USER` | Usuario con el que corre el proceso (evita usar root) |
| `HEALTHCHECK` | Comando que verifica si la app está sana |
| `CMD` | Comando que se ejecuta **cuando arranca** el contenedor |

```mermaid
flowchart LR
    A[📄 Dockerfile] -- docker build --> B[🖼️ Imagen]
    B -- docker run --> C[📦 Contenedor 1]
    B -- docker run --> D[📦 Contenedor 2]
    B -- docker push --> E[(☁️ Registro<br/>Docker Hub / Amazon ECR)]
```

---

## 5. Manos a la obra: tu primera imagen

### 5.1 Descargar el código

El código del juego (carpeta `app/`) está en el repositorio de la **Parte 2**. Clónalo y entra a la carpeta `app`:

```bash
git clone https://github.com/carotechie/workshop-piura-ecs
cd workshop-piura-ecs/app
```

> 📍 **Todos los comandos `docker build` de esta guía se ejecutan desde `workshop-piura-ecs/app`**, donde están el `Dockerfile`, `server.js`, `package.json` y `public/`. Si ejecutas `docker build` en otra carpeta verás errores como `failed to read dockerfile` o `COPY failed`.

Ábrelo en VS Code:

```bash
code .
```

Estructura de `app/`:

```text
app/
├── Dockerfile          ← instrucciones para construir la imagen
├── .dockerignore       ← archivos que NO se copian a la imagen
├── package.json        ← dependencias de Node.js
├── package-lock.json   ← versiones exactas de las dependencias
├── server.js           ← servidor web (Express)
└── public/             ← el juego: HTML, CSS y JavaScript
    ├── index.html
    ├── style.css
    └── game.js
```

### 5.2 El juego: Corre Piura 🌊

Un muñequito o una muñequita piurana corre escapando de la **crecida del río Piura**. Salta **algarrobos**, **casas** y **burritos**, y recoge **mangos** 🥭. Si choca, el agua se acerca… ¡y si lo alcanza, pierde!

La app es un servidor **Node.js + Express** que:

- Sirve el juego en `/`
- Responde `/health` → `{"status":"ok"}` (lo usaremos con el Load Balancer en la Parte 2)
- Responde `/api/info` → nombre del contenedor y versión
- Recibe `/api/score` al terminar cada partida y lo escribe en los **logs** (en la Parte 2 lo veremos en CloudWatch)

### 5.3 Leer el Dockerfile

```dockerfile
# 1. Imagen base: Node 24 sobre Alpine Linux
FROM node:24-alpine

# 2. Carpeta de trabajo
WORKDIR /app

# 3. Primero solo las dependencias… y las instalamos (capa en caché)
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

# 4. Luego el código
COPY server.js ./
COPY public ./public

# 5. Variables de entorno
ENV NODE_ENV=production \
    PORT=3000 \
    APP_VERSION=v1

# 6. Puerto de la app
EXPOSE 3000

# 7. No corremos como root
USER node

# 8. Chequeo de salud
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1

# 9. Comando de arranque
CMD ["node", "server.js"]
```

> ⚠️ **Si copias este Dockerfile a mano:** en un Dockerfile los comentarios (`#`) van **en su propia línea**, nunca al final de una instrucción. Un `# comentario` después de `ENV` o `EXPOSE` hace que Docker falle con `Syntax error - can't find = in "#"`. Lo más fácil es usar el que ya viene en la carpeta `app/`.

> 💡 **¿Por qué copiamos `package.json` antes que el código?** Si solo cambias `game.js`, Docker reutiliza la capa de `npm ci` desde la caché y el build tarda segundos en lugar de minutos.

### 5.4 Construir la imagen

Primero instala las dependencias para generar `package-lock.json` (el Dockerfile lo necesita):

```bash
npm install
```

Luego construye la imagen:

```bash
docker build -t corre-piura:v1 .
```

- `-t corre-piura:v1` → nombre (`corre-piura`) y **tag** (`v1`) de la imagen
- `.` → el **contexto** del build (la carpeta actual, donde está el Dockerfile)

```bash
docker images corre-piura
```

```text
REPOSITORY    TAG   IMAGE ID       CREATED          SIZE
corre-piura   v1    3f2a…          10 seconds ago   ~2xx MB
```

![docker build exitoso](images/setup-30-docker-build.png)
<!-- TODO imagen: terminal con la salida de docker build terminando OK -->

### 5.5 Ejecutar el contenedor

```bash
docker run -d --name corre-piura -p 8080:3000 corre-piura:v1
```

- `-d` → en segundo plano (*detached*)
- `--name corre-piura` → nombre del contenedor
- `-p 8080:3000` → el puerto **8080 de tu laptop** se conecta con el **3000 del contenedor**

### 5.6 Verificar que funciona

```bash
docker ps
curl http://localhost:8080/health
curl http://localhost:8080/api/info
```

Abre el navegador en **<http://localhost:8080>** y ¡juega! 🎮

En la parte de abajo verás **"Servido por el contenedor `abc123…`"**: ese es el ID de tu contenedor.

![Corre Piura en el navegador](images/setup-31-game-localhost.png)
<!-- TODO imagen: el juego Corre Piura corriendo en localhost:8080 -->

---

## 6. Administrar contenedores

| Acción | Comando |
|---|---|
| Ver contenedores en ejecución | `docker ps` |
| Ver todos (también los detenidos) | `docker ps -a` |
| Ver logs (en vivo) | `docker logs -f corre-piura` (sal con `Ctrl+C`) |
| Ver el estado del health check | `docker inspect --format '{{.State.Health.Status}}' corre-piura` |
| Entrar al contenedor | `docker exec -it corre-piura sh` (sal con `exit`) |
| Ver uso de CPU/memoria | `docker stats --no-stream` |
| Detener | `docker stop corre-piura` |
| Iniciar de nuevo | `docker start corre-piura` |
| Eliminar | `docker rm -f corre-piura` |

### 🧪 Ejercicio 1: mira los logs mientras juegas

```bash
docker logs -f corre-piura
```

Juega una partida. Cuando pierdas, verás una línea como esta:

```json
{"ts":"…","event":"game_over","host":"abc123…","version":"v1","player":"Carolina","character":"chica","score":512,"meters":432,"mangos":8}
```

### 🧪 Ejercicio 2: dos contenedores a partir de la misma imagen

```bash
docker run -d --name corre-piura-v2 -p 8081:3000 -e APP_VERSION=v2 corre-piura:v1
```

Abre <http://localhost:8080> y <http://localhost:8081>. Ambos usan **la misma imagen**, pero son **contenedores distintos**: tienen otro *hostname* y otra versión (que pasamos con `-e`). 📜 Una receta, 🍽️🍽️ dos platos.

### 🧪 Ejercicio 3: cambia el juego y reconstruye

1. En `public/game.js`, cambia la gravedad: `const GRAVITY = 2300;` → `1600` (saltos de luna 🌙).
2. Reconstruye con un tag nuevo y ejecuta:

```bash
docker build -t corre-piura:v2 .
docker rm -f corre-piura-v2
docker run -d --name corre-piura-v2 -p 8081:3000 -e APP_VERSION=v2 corre-piura:v2
```

¿Notaste que `npm ci` salió **CACHED**? Es la caché de capas en acción.

---

## 7. ¿Quieres cambiar el juego? Usa Kiro

El juego **Corre Piura** está en `public/game.js`. Puedes modificarlo sin saber JavaScript — Kiro puede hacerlo por ti.

### ¿Qué es Kiro?

Kiro es un asistente de desarrollo con IA que entiende tu código y hace cambios concretos. No tienes que explicarle la estructura del proyecto; la lee solo.

### Cómo usarlo

1. Abre la carpeta `app/` en VS Code: `code .`
2. Abre Kiro desde la barra lateral (ícono de Kiro) o con `Cmd+Shift+K` (macOS) / `Ctrl+Shift+K` (Windows/Linux).
3. Escribe lo que quieres cambiar en lenguaje natural.

### Ideas de cambios para probar

```
"Cambia la gravedad del juego para que los saltos sean más lentos y flotantes"

"Agrega un nuevo obstáculo al juego que sea una ola del río"

"Cambia el personaje principal para que se llame Valentina en lugar de Carolina"

"Haz que los mangos valgan 20 puntos en lugar de 10"

"Cambia el color de fondo del juego a un tono de atardecer piurano"
```

### ¿Por qué funciona bien para el workshop?

- Los cambios en `game.js` no afectan el servidor ni el Dockerfile — el juego es 100% frontend.
- Después de cada cambio solo necesitas reconstruir la imagen y volver a correr el contenedor:

```bash
docker rm -f corre-piura
docker build -t corre-piura:v2 .
docker run -d --name corre-piura -p 8080:3000 -e APP_VERSION=v2 corre-piura:v2
```

- Luego en la Parte 2 subes esa versión modificada a ECR y la despliegas en Fargate — el mismo flujo, con tu propio juego.

---

## 8. Limpieza

```bash
docker rm -f corre-piura corre-piura-v2
```

> ⚠️ **No borres la imagen `corre-piura:v1`**: la subirás a Amazon ECR en la **Parte 2**.

---

## 9. Trucos para la consola de AWS

La consola de AWS tiene funciones que mucha gente no usa. Estos trucos te ahorran tiempo en el workshop y en el día a día.

### 🔍 Barra de búsqueda global (`/` o `Alt+S`)

Desde cualquier página, presiona `/` o `Alt+S` para buscar cualquier servicio, recurso o acción. No necesitas navegar por los menús.

### ⭐ Favoritos en la barra superior

Haz clic en el ⭐ junto al nombre de cualquier servicio para fijarlo en la barra superior. Durante el workshop fija: **ECR, ECS, CloudWatch, IAM**.

### 🕐 CloudShell — una terminal en el navegador

Haz clic en el ícono de terminal `>_` en la barra superior para abrir **AWS CloudShell**: una terminal con la AWS CLI ya configurada con tus credenciales. No necesitas instalar nada. Útil si olvidaste configurar la CLI en tu laptop.

### 📌 Selector de región — siempre visible

La región activa aparece en la esquina superior derecha. **Un error muy común es estar en la región equivocada** y no encontrar los recursos. Para el workshop siempre debe decir **Ohio**.

### 🔔 Notificaciones y errores

La campana 🔔 y el ícono de alerta en la barra superior muestran errores recientes de la consola. Si algo falla sin mensaje claro, revisa ahí primero.

### 📋 Copiar ARNs con un clic

En la mayoría de los recursos, al pasar el cursor sobre el ARN o el ID aparece un ícono de copiar. Úsalo en lugar de seleccionar el texto — evita errores de espacios.

### 🏷️ Resource Groups & Tag Editor

**Resource Groups & Tag Editor** → **Tag Editor** → busca por región y tipo de recurso. Te muestra todos los recursos con su tag `Name`, útil para encontrar exactamente cuáles son los tuyos cuando compartes cuenta con otros estudiantes.

### ⌚ Verificar que un recurso ya está activo

Muchos recursos tienen un indicador de estado. Si acabas de crear el cluster y la task definition no lo ve todavía, espera 10 segundos y recarga. La consola no siempre se actualiza sola.

---

## 10. Solución de problemas

| Problema | Solución |
|---|---|
| `Cannot connect to the Docker daemon` | Docker Desktop no está abierto. Ábrelo y espera a que diga **Engine running**. |
| `port is already allocated` | El puerto 8080 está en uso. Usa otro: `-p 8090:3000`. |
| `docker: command not found` (Windows) | Cierra y vuelve a abrir Git Bash después de instalar Docker Desktop. |
| Docker Desktop no arranca en Windows / WSL 2 no se instala | Sigue la sección [🛠️ Windows: Docker Desktop no arranca](#️-windows-docker-desktop-no-arranca-ya-ejecuté-lo-que-docker-me-indicó) en 1.5. |
| `npm ci` falla en el build | Revisa tu conexión a internet; el build descarga dependencias desde npm. |
| `aws: command not found` | Reabre la terminal. En Windows, verifica que el instalador MSI haya terminado bien. |
| `InvalidClientTokenId` en `aws sts get-caller-identity` | Tu sesión expiró o usas otro perfil. Ejecuta `aws login --profile workshop` y `export AWS_PROFILE=workshop`. |
| El correo "ya está registrado" en AWS | Ese correo ya se usó en AWS: usa uno nuevo para ser elegible al Free plan. |

---

➡️ **Siguiente:** [Parte 2 — Del contenedor a la nube con Amazon ECR y ECS](https://github.com/carotechie/workshop-piura-ecs)

#AWSUserGroupPiura #AWSCommunity #Docker #Containers
