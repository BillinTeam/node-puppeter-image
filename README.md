# 🐳 node-puppeter-image

Imagen Docker base de **Node.js** preparada para construir y ejecutar aplicaciones Node que necesitan un entorno de sistema completo: compilación nativa, Chrome/Puppeteer, Java, Python, Ghostscript y conversión de imágenes/PDF.

Este repositorio **no contiene una aplicación**. Publica una imagen reutilizable. Las apps Node parten de ella en su propio `Dockerfile`, por ejemplo:

```dockerfile
FROM <REGISTRY_REPOSITORY>/puppeter:2.26.1
```

Así cada servicio no tiene que reinstalar las mismas librerías del sistema en cada build.

---

## 🎯 Para qué sirve

La imagen parte de Node oficial y añade las dependencias que suelen hacer falta en los servicios de Billin:

- 🟢 Runtime de Node.js
- 🧰 Herramientas de compilación (`gcc`, `g++`, `make`, Python)
- ☕ Java (`default-jre`)
- 🌐 Librerías de Chrome/Chromium para Puppeteer (GTK, NSS, GBM, fuentes, etc.)
- 📄 Ghostscript, útil en flujos de PDF
- 🖼️ Ajustes de política de ImageMagick para permitir PDF y limitar el tamaño de las imágenes procesadas

El `WORKDIR` por defecto es `/usr/src/app`.

---

## 📦 Imágenes disponibles

Las imágenes actuales se publican en **Google Artifact Registry** (`europe-west1`).

La ruta completa sale de la variable de GitHub `REGISTRY_REPOSITORY`:

```text
${REGISTRY_REPOSITORY}/puppeter:<versión>
```

Ejemplo de forma:

```text
europe-west1-docker.pkg.dev/<PROJECT_ID>/<REPOSITORY>/puppeter:2.26.1
```

### 🔐 Autenticación para descargar

Si el repositorio de Artifact Registry es privado:

```bash
gcloud auth configure-docker europe-west1-docker.pkg.dev
```

### 🟢 Actual: `2.26.1` (Node.js 26)

Imagen recomendada para servicios nuevos o ya migrados a Node 26.

```bash
docker pull ${REGISTRY_REPOSITORY}/puppeter:2.26.1
```

### 🟡 Compatibilidad: `0.20.0` (Node.js 20)

Imagen publicada para cargas que todavía necesitan Node 20.

```bash
docker pull ${REGISTRY_REPOSITORY}/puppeter:0.20.0
```

> 💡 Fija siempre una versión concreta en el `FROM` de la aplicación. Evita depender de un tag flotante en producción.

### 📜 Imágenes anteriores en GHCR

Hasta diciembre de 2026 las imágenes se publicaban en GitHub Container Registry:

| Tag | Node.js | Pull |
| --- | --- | --- |
| `2.26.0` | 26.x | `ghcr.io/billinteam/node-puppeter-image:2.26.0` |
| `2.20.3` | 20.x | `ghcr.io/billinteam/node-puppeter-image:2.20.3` |
| `2.20.1` | 20.x | `ghcr.io/billinteam/node-puppeter-image:2.20.1` |
| `2.10` | 16.x | `ghcr.io/billinteam/node-puppeter-image:2.10` |

Esas referencias se mantienen solo como histórico. Las publicaciones nuevas van a Artifact Registry.

---

## 🚀 Cómo usar la imagen en una app Node

1. Autentícate contra Artifact Registry si hace falta.
2. Usa la imagen como base.
3. Copia el código, instala dependencias y arranca el proceso como en cualquier `Dockerfile` de Node.

```dockerfile
FROM europe-west1-docker.pkg.dev/<PROJECT_ID>/<REPOSITORY>/puppeter:2.26.1

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

CMD ["node", "index.js"]
```

Sustituye `<PROJECT_ID>` y `<REPOSITORY>` por los valores reales de `REGISTRY_REPOSITORY`.

---

## 🏷️ Cómo generar una versión nueva

Cada publicación necesita un **tag nuevo**. El workflow sube exactamente el tag escrito en `.github/workflows/publish.yml`.

### 1. Cambia la imagen

Edita `Dockerfile` con lo que haga falta:

- versión de Node en la línea `FROM`
- paquetes `apt`
- ajustes de sistema (ImageMagick, certificados, etc.)

### 2. Elige el número de versión

Actualiza el tag al final de `.github/workflows/publish.yml`:

```yaml
tags: ${{ vars.REGISTRY_REPOSITORY }}/puppeter:2.26.1
```

Criterio práctico:

| Cambio | Ejemplo de bump |
| --- | --- |
| Parche o rebuild de la misma línea de Node | `2.26.1` → `2.26.2` |
| Nueva línea de Node u otro cambio incompatible | `2.26.1` → `2.27.0` o una línea propia, como `0.20.0` para Node 20 |
| Cambio grande de base o de contrato de la imagen | sube el major |

No reutilices un tag ya publicado para un cambio incompatible: las apps que lo tengan fijado recibirían otra imagen en el siguiente pull.

### 3. Documenta el cambio

Añade la versión nueva al historial de este README: tag, versión de Node y qué cambió.

### 4. Publica

Haz commit y push a `main`:

```bash
git add Dockerfile .github/workflows/publish.yml README.md
git commit -m "chore: publish puppeter image 2.26.2"
git push origin main
```

El workflow **Publish** construye la imagen y la sube a Artifact Registry.

También hay una reconstrucción programada todos los días a las **08:00 UTC**. Ese cron vuelve a publicar **el mismo tag** que esté ahora en `publish.yml`, partiendo de la imagen base actual y aplicando `apt-get upgrade`. Sirve para recoger parches de seguridad sin cambiar el número de versión.

### ✅ Comprobaciones antes de darla por buena

- El workflow de GitHub Actions ha terminado en verde.
- El tag nuevo aparece en Artifact Registry.
- Un `docker pull` de esa versión funciona.
- Una app de prueba arranca sobre la imagen nueva.

---

## ⚙️ Publicación automática

El workflow `.github/workflows/publish.yml`:

- se dispara en cada push a `main`
- se dispara cada día a las 08:00 UTC
- autentica contra Artifact Registry con el secreto `GCP_ARTIFACT_REGISTRY_KEY`
- publica en `${{ vars.REGISTRY_REPOSITORY }}/puppeter:<versión>`

Para que publique bien tienen que existir en el repositorio de GitHub:

- el secreto `GCP_ARTIFACT_REGISTRY_KEY` con la clave JSON de la service account
- la variable `REGISTRY_REPOSITORY` con la ruta `europe-west1-docker.pkg.dev/<PROJECT_ID>/<REPOSITORY>`

---

## 📚 Historial de versiones publicadas

### `2.26.1` — 30 dic 2026

- 🚚 Primera línea publicada en Google Artifact Registry
- 🟢 Base `node:26-bookworm`
- 🛠️ Incluye `apt-get upgrade` en el build
- 🔖 Tag Git asociado: `v2.26.1`

### `0.20.0` — 30 dic 2026

- 🟡 Imagen de compatibilidad en Artifact Registry
- 🟢 Base `node:20`
- 🎯 Pensada para servicios que aún no han pasado a Node 26
- 🔖 Tag Git asociado: `v0.20.0`

### `2.26.0` — 29 dic 2026

- ⬆️ Salto de Node 20 a Node 26 (`node:26-bookworm`)
- 🛡️ El build pasa a ejecutar `apt-get upgrade`
- 📦 Última publicación de esta línea en GHCR antes de migrar el registry

### `2.20.3` — 4 dic 2024

- 🔁 Republicación de la línea Node 20
- 🟢 Base `node:20`

### `2.20.2` — 2 may 2024

- 🖼️ Ajuste de ImageMagick: límites de ancho y alto a `1MP`
- 🟢 Base `node:20`

### `2.20.1` — 31 ene 2024

- 🐍 Sustituye `python` por `python-is-python3` y añade `2to3`
- 🟢 Primera línea estable documentada sobre Node 20

### `2.20` — 31 ene 2024

- ⬆️ Salto de Node 16 a Node 20

### `2.10` — 21 jul 2023

- 📄 Permite la conversión de PDF en ImageMagick
- 🟢 Base Node 16

### `2.9` — 3 jul 2023

- 📚 Añade `libgbm-dev`, necesaria para Chrome/Puppeteer

### Versiones anteriores

- 🟢 Node 16 (junio 2023), sustituyendo Node 14
- 📄 Ghostscript (septiembre 2021)
- ☕ `default-jre` (junio 2021)
- 🎬 Primera versión de la imagen sobre Node 14 (diciembre 2020)
