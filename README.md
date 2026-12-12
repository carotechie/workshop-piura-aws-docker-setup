# 🐳 Workshop Piura — Parte 1: Del código al contenedor

> **AWS User Group Piura** · Speaker: Carolina Herrera Monteza
> 🇬🇧 [English version](README.en.md)

En esta primera parte vas a:

1. Preparar tu laptop (Git, GitHub, VS Code, Docker, AWS CLI).
2. Crear tu **primera cuenta de AWS** con la **nueva experiencia de registro** (*Sign up for AWS (new)*) y el **Free plan**.
3. Crear un **usuario IAM** para usar la AWS CLI de forma segura.
4. Construir tu **primera imagen Docker** con el juego **Corre Piura 🌊** y ejecutarla en un contenedor.

Al terminar, tu juego estará corriendo en tu laptop y estarás listo para la [Parte 2: Del contenedor a la nube (ECR + ECS)](../workshop-piura-ecs/README.md).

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
- [2. Crear tu primera cuenta de AWS (nueva experiencia)](#2-crear-tu-primera-cuenta-de-aws-nueva-experiencia)
- [3. Crear un usuario IAM para la AWS CLI](#3-crear-un-usuario-iam-para-la-aws-cli)
- [4. Docker: conceptos básicos](#4-docker-conceptos-básicos)
- [5. Manos a la obra: tu primera imagen](#5-manos-a-la-obra-tu-primera-imagen)
- [6. Administrar contenedores](#6-administrar-contenedores)
- [7. ¿Quieres cambiar el juego? Usa Kiro](#7-quieres-cambiar-el-juego-usa-kiro)
- [8. Limpieza](#8-limpieza)
- [9. Trucos para la consola de AWS](#9-trucos-para-la-consola-de-aws)
- [10. Solución de problemas](#10-solución-de-problemas)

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

Configura tu nombre y correo (los usarás en tus commits):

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

## 2. Crear tu primera cuenta de AWS (nueva experiencia)

Desde 2026, AWS tiene una **nueva experiencia de registro** llamada **Sign up for AWS (new)**. Es más simple que la anterior:

- Puedes registrarte con tu correo o con una cuenta que ya tienes: **Google, GitHub, Apple o Amazon**.
- **A la mayoría** de las personas no les piden tarjeta de crédito.
- Te inscribe automáticamente en el **Free plan**: **USD 100 en créditos** al registrarte y **hasta USD 100 más** completando actividades, durante **hasta 6 meses** (o hasta que se acaben los créditos, lo que ocurra primero).
- AWS crea tu **primer proyecto** con una configuración recomendada.

> ⚠️ **Importante — correo nuevo:** si ese correo (o tú) ya tuvo una cuenta de AWS, **no** serás elegible para el Free plan ni para los créditos. Usa un correo que **nunca** se haya registrado en AWS.

> ⚠️ **No hagas esto en tu cuenta Free plan:** unirte a una **AWS Organization** o configurar **AWS Control Tower** hace que pierdas los créditos del Free Tier.

### 2.1 Ir a la página de registro

1. Entra a <https://aws.amazon.com/> y haz clic en **Create an AWS Account** (*Crear una cuenta de AWS*).
2. Elige la opción **Sign up for AWS (new)**.
   - *Sign up for AWS (advanced)* es para casos con requisitos especiales (por ejemplo, cargas reguladas) y **no** es la que usaremos.

![Página de registro: Sign up for AWS (new)](images/setup-10-signup-new.png)
<!-- TODO imagen: página de registro mostrando las opciones "Sign up for AWS (new)" y "(advanced)" -->

### 2.2 Elegir cómo iniciar sesión

3. Escribe tu **correo nuevo** **o** elige **Google / Apple / GitHub / Amazon**.
   - Si eliges un proveedor externo, te enviará a esa página para autorizar y luego te traerá de vuelta a AWS.
   - ⚠️ Si tu navegador ya tiene una sesión de Google abierta, se usará **esa** cuenta. Usa una ventana de incógnito si quieres usar otra.

![Elegir método de registro](images/setup-11-signup-method.png)
<!-- TODO imagen: pantalla para ingresar correo o elegir Google/Apple/GitHub/Amazon -->

### 2.3 Tus datos

4. Escribe tu **nombre** y haz clic en **Continue**.
5. Ingresa el **código de verificación** que te llegó por correo.
6. Crea una **contraseña**: entre 8 y 128 caracteres, con al menos 3 tipos de caracteres (mayúsculas, minúsculas, números, símbolos), y distinta a tu correo.

![Código de verificación](images/setup-12-verify-email.png)
<!-- TODO imagen: pantalla para ingresar el código de verificación enviado por correo -->

### 2.4 Información de contacto

7. Completa tu **información de contacto** (dirección, país, teléfono) y haz clic en **Continue**.

> 🌎 **Dato clave:** en la nueva experiencia **no eliges la región**. AWS asigna la región de tu proyecto **según el país** de tu dirección de contacto, entre **US East (Ohio) `us-east-2`**, **Europe (Stockholm) `eu-north-1`** y **Asia Pacific (Sydney) `ap-southeast-2`**. Si cambias tu dirección después, la región **no cambia**. En este workshop usaremos **`us-east-2` (Ohio)**.

![Información de contacto](images/setup-13-contact-info.png)
<!-- TODO imagen: formulario de información de contacto -->

### 2.5 (Solo si te lo piden) Método de pago

8. En algunos casos AWS te pedirá una tarjeta para **verificar tu identidad**. Se hace una retención temporal de **USD 1** (o su equivalente) por 3 a 5 días. **No se te cobra** mientras sigas en el **Free plan**.

![Verificación con tarjeta (opcional)](images/setup-14-payment-verification.png)
<!-- TODO imagen: pantalla de verificación con tarjeta, solo si aparece -->

### 2.6 ¡Listo! Tu primer proyecto

9. AWS crea tu **primer proyecto** y te lleva a la **consola**. 🎉

![Consola de AWS con el primer proyecto](images/setup-15-console-home.png)
<!-- TODO imagen: consola de AWS recién creada mostrando el proyecto -->

### 2.7 Revisar región, plan y créditos

1. **Región del proyecto:** ve a **AWS Settings** (<https://settings.aws.com>) → **Project** → **Overview** → **Additional info**. Verifica que diga **US East (Ohio) / us-east-2**.
2. **Plan y créditos:** en la consola, abre **Billing and Cost Management → Credits**. Deberías ver tus créditos del Free Tier.
3. **Ganar USD 100 extra:** en la página de inicio de la consola, en el widget **Explore AWS**, filtra por **Earn AWS credits** y completa actividades (tienes 6 meses).
4. En la esquina superior derecha de la consola, verifica que la región seleccionada sea **US East (Ohio)**.

![AWS Settings: región del proyecto](images/setup-16-project-region.png)
<!-- TODO imagen: AWS Settings > Project > Overview > Additional info con la región -->

![Créditos del Free Tier](images/setup-17-credits.png)
<!-- TODO imagen: Billing and Cost Management > Credits -->

> 🔐 **Seguridad de tu login:** si te registraste con Google, GitHub, Apple o Amazon, activa la **verificación en dos pasos** en ese proveedor. <!-- ⚠️ POR VALIDAR: dónde se activa la MFA para logins con correo/contraseña en la nueva experiencia -->

---

## 3. Crear un usuario IAM para la AWS CLI

La AWS CLI necesita credenciales. Vamos a crear un **usuario IAM** que **solo** se usará desde la terminal y que tiene **únicamente** los permisos que necesita el workshop.

### 3.1 Crear la policy del workshop

> 📌 **Si compartes cuenta con otros estudiantes**, el administrador ya creó la policy y tu usuario IAM. Salta directamente al paso [3.3 Crear la access key](#33-crear-la-access-key).

1. En la consola busca **IAM** → **Policies** → **Create policy**.
2. Elige la pestaña **JSON**, borra lo que haya y pega el contenido de [`iam/workshop-piura-scoped-policy.json`](iam/workshop-piura-scoped-policy.json).
3. Haz clic en **Next**. En **Policy name** escribe: `WorkshopPiuraScopedPolicy`.
4. Haz clic en **Create policy**.

![Crear policy con JSON](images/setup-20-iam-create-policy.png)
<!-- TODO imagen: IAM > Policies > Create policy, pestaña JSON con la policy pegada -->

<details>
<summary>📖 ¿Qué permisos da esta policy?</summary>

| Permiso | Alcance | Para qué |
|---|---|---|
| `ecr:GetAuthorizationToken` | Cualquier recurso | Hacer login en ECR con `docker login` |
| Acciones de ECR (push/pull/create/delete) | Solo repositorios que terminen en `-<username>` | Publicar y gestionar tu imagen |
| Acciones de ECS (cluster/task-def/service) | Solo recursos que terminen en `-<username>` | Desplegar tu contenedor |
| `ec2:Describe*` | Cualquier recurso (solo lectura) | Ver la VPC y subnets disponibles |
| Crear/modificar/eliminar Security Groups | Solo SGs con tag `Name` = `*-<username>` | Crear tu firewall |
| `logs:*` sobre el log group | Solo `/ecs/*-<username>` | Ver los logs de tu contenedor |
| `cloudwatch:*` sobre dashboards | Solo dashboards que terminen en `-<username>` | Crear tu dashboard |
| `iam:CreateRole` / `iam:PassRole` | Solo `ecsTaskExecutionRole-<username>` | Crear el rol que permite a ECS bajar la imagen y escribir logs |
| `iam:CreateServiceLinkedRole` | Solo para ECS y autoscaling | Roles internos que AWS crea la primera vez |

La variable `${aws:username}` en la policy se reemplaza automáticamente por el nombre del usuario IAM que ejecuta la acción — así cada estudiante solo puede tocar sus propios recursos.

</details>

### 3.2 Crear el usuario

1. **IAM** → **Users** → **Create user**.
2. **User name:** el nombre de usuario del estudiante (p.ej. `cherrera`). Debe ser corto, en minúsculas y sin espacios — ese mismo nombre se usará como sufijo en todos los recursos.
3. Marca **Provide user access to the AWS Management Console** si el estudiante usará la consola web. Elige **Custom password** y asigna una contraseña temporal.
4. **Permissions options:** elige **Attach policies directly**, busca `WorkshopPiuraScopedPolicy` y márcala. Haz clic en **Next**.
5. Haz clic en **Create user**.

![Crear usuario IAM](images/setup-21-iam-create-user.png)
<!-- TODO imagen: IAM > Users > Create user, paso de permisos con WorkshopPiuraPolicy marcada -->

### 3.3 Crear la access key

1. Abre el usuario → pestaña **Security credentials**.
2. En **Access keys** → **Create access key**.
3. **Use case:** **Command Line Interface (CLI)**. Marca la confirmación y haz clic en **Next** → **Create access key**.
4. Haz clic en **Download .csv file** y guárdalo en un lugar seguro.

![Crear access key](images/setup-22-iam-access-key.png)
<!-- TODO imagen: pantalla de Create access key con el caso de uso CLI -->

> 🚨 **Tus access keys son como la llave de tu casa.** Nunca las subas a GitHub, no las compartas en el chat del evento ni les tomes foto. Al terminar el workshop, **desactívalas o elimínalas**.

### 3.4 Configurar la AWS CLI

```bash
aws configure
```

```text
AWS Access Key ID [None]: AKIA................
AWS Secret Access Key [None]: ........................................
Default region name [None]: us-east-2
Default output format [None]: json
```

**✅ Verifica:**

```bash
aws sts get-caller-identity
```

Deberías ver algo así:

```json
{
    "UserId": "AIDA................",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/cherrera"
}
```

El campo `Arn` termina en tu nombre de usuario (p.ej. `cherrera`). Ese nombre es el sufijo que usarás en todos los recursos de la Parte 2.

> 💡 **Alternativa sin access keys:** la nueva experiencia también permite iniciar sesión en la CLI con `aws login` (AWS CLI 2.32.0 o superior), usando credenciales temporales. En este workshop usamos el usuario IAM para que el flujo sea el mismo en todas las laptops.

---

## 4. Docker: conceptos básicos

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

```bash
git clone <URL_DEL_REPO>
cd <NOMBRE_DEL_REPO>/workshop-piura-ecs/app
```
<!-- TODO: reemplazar <URL_DEL_REPO> y <NOMBRE_DEL_REPO> por el repositorio de GitHub del workshop -->

Ábrelo en VS Code:

```bash
code .
```

Estructura:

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
FROM node:24-alpine                       # 1. Imagen base: Node 24 sobre Alpine Linux
WORKDIR /app                              # 2. Carpeta de trabajo
COPY package.json package-lock.json ./    # 3. Primero solo las dependencias…
RUN npm ci --omit=dev && npm cache clean --force   #    …y las instalamos (capa en caché)
COPY server.js ./                         # 4. Luego el código
COPY public ./public
ENV NODE_ENV=production PORT=3000 APP_VERSION=v1   # 5. Variables de entorno
EXPOSE 3000                               # 6. Puerto de la app
USER node                                 # 7. No corremos como root
HEALTHCHECK ... CMD wget -qO- http://localhost:3000/health || exit 1   # 8. Chequeo de salud
CMD ["node", "server.js"]                 # 9. Comando de arranque
```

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
| WSL 2 no se instala | Activa la virtualización en la BIOS y ejecuta `wsl --update` en PowerShell como administrador. |
| `npm ci` falla en el build | Revisa tu conexión a internet; el build descarga dependencias desde npm. |
| `aws: command not found` | Reabre la terminal. En Windows, verifica que el instalador MSI haya terminado bien. |
| `InvalidClientTokenId` en `aws sts get-caller-identity` | Copiaste mal la access key. Ejecuta `aws configure` de nuevo. |
| El correo "ya está registrado" en AWS | Ese correo ya se usó en AWS: usa uno nuevo para ser elegible al Free plan. |

---

➡️ **Siguiente:** [Parte 2 — Del contenedor a la nube con Amazon ECR y ECS](../workshop-piura-ecs/README.md)

#AWSUserGroupPiura #AWSCommunity #Docker #Containers
