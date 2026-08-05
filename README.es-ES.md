

# PhotoSplat3D

<p align="center">
    <img src="./images/app_logo.jpg" alt="app_icon" width="150" />
</p>

<p align="center">
  <strong>Convierte fotos en modelos de Gaussian Splat 3D — de forma instantánea y privada en el dispositivo</strong>
</p>

<p align="center">
  <a href="README_cn.md">README en chino</a> •
  <a href="#downloads">Descargas</a> •
  <a href="#quick-start">Inicio Rápido</a> •
  <a href="#features">Características</a>
</p>

---

Un fork optimizado para escritorio del proyecto [ml-sharp](https://apple.github.io/ml-sharp/) para la reconstrucción de Gaussian Splatting 3D (3DGS) a partir de una sola imagen.

Sitio web oficial: <https://www.photosplat3d.com/>

<p align="center">
    <img src="./images/mac_en_1.jpeg" alt="app_icon" width="520" />
</p>

<p align="center">
    <img src="./images/mac_en_2.jpeg" alt="app_icon" width="520" />
</p>

## Descargas

### 🖥️ Aplicación para Mac (Versión completa)
**[Descargar PhotoSplat3D para Mac](https://www.photosplat3d.com/en/)**

Convierte fotos 2D en modelos 3D Gaussian Splat con un solo clic.

**Características:**

- Fotos normales y panorámicas de 180°/360°
- Procesamiento por lotes
- Renderizado local
- Generación de imágenes a partir de texto con IA (Nano Banana Pro)

**Requisitos:** macOS con Apple Silicon (M2 o posterior)

### ᯅ Aplicación para Vision Pro
**[Descargar en App Store](https://apps.apple.com/us/app/photosplat-3d/id6757570552)**

Crea y explora Gaussian Splat 3D directamente en Apple Vision Pro.

**Características:**

- Conversión de fotos a 3D en el dispositivo
- Importar y visualizar archivos .ply
- Interacción espacial con controles por gestos
- Totalmente privado: sin nube, sin subidas

**Requisitos:** Apple Vision Pro (versiones M2 y M5) con visionOS 26+


---

## Características

- 📸 **Imagen única → Escena 3D**: Convierte cualquier foto en un modelo de Gaussian Splat `.ply`
- 🖥️ **GUI de escritorio**: Interfaz amigable construida con CustomTkinter
- ⌨️ **Flujo de trabajo CLI**: Procesamiento por lotes y renderizado automatizado
- 🌐 **Soporte para panoramas**: Preprocesamiento equirectangular de 180° y 360°
- 🎨 **Múltiples estrategias**: Modos de proyección Cube6, Ring8, Ring12, Front4, Front6
- ⚡ **Cómputo flexible**: Soporte para CPU, MPS (Apple Silicon) o CUDA

---

## Inicio Rápido

### Requisitos previos

Antes de comenzar, asegúrate de tener:

- **Git** (para clonar el repositorio)
- **Python 3.10+** (se recomienda Python 3.13)
  - Debe incluir los módulos `venv` y `tkinter`
- **Sistema operativo**: macOS o Linux
- **Conexión a Internet**: Para descargar dependencias y modelos
- **GPU opcional**:
  - Inferencia: CPU / MPS / CUDA
  - Renderizado de video: solo CUDA

**Verifica tu entorno:**

```bash
git --version
python3 --version
python3 -m venv --help
python3 -m tkinter
```

### Instalación

**Opción 1: Configuración automatizada (recomendada)**

```bash
git clone https://github.com/zlinoliver/PhotoSplat3D.git
cd ml-sharp
bash scripts/bootstrap.sh
```

El script de bootstrap:

- Creará un entorno virtual
- Validará la versión de Python y las dependencias
- Instalación de todos los paquetes necesarios
- Configurará el proyecto en modo editable

**Opción 2: Configuración manual**

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

### Uso

**Iniciar la aplicación GUI:**

```bash
sharp gui
```

O alternativamente:

```bash
PYTHONPATH=src python3 -m sharp.gui.launcher
```

**Interfaz de línea de comandos (CLI):**

```bash
# Generar 3D .ply a partir de imagen(s)
sharp predict -i input/ -o output/

# Renderizar video de trayectoria (requiere CUDA)
sharp render -i output/ -o output/renderings/
```

### Notas para la primera ejecución

- El punto de control del modelo (~300 MB) se descarga automáticamente en la primera inferencia
- Ubicación predeterminada del caché: `~/.cache/torch/hub/checkpoints/`
- Salida predeterminada de la GUI: `~/Desktop/SHARP_Output`

---

## Opciones de CLI

### `sharp predict`

Convierte imágenes en modelos 3D Gaussian Splat.

```bash
sharp predict -i INPUT -o OUTPUT [OPTIONS]
```

**Opciones comunes:**

| Opción | Valores | Descripción |
|--------|--------|-------------|
| `--device` | `default`, `cpu`, `mps`, `cuda` | Dispositivo de cómputo |
| `--render` | - | Genera vistas preliminares (se recomienda CUDA) |
| `--panorama` | `auto`, `180`, `360`, `none` | Modo de detección de panoramas |
| `--panorama-strategy` | `cube6`, `ring8`, `ring12`, `front4`, `front6` | Estrategia de proyección |
| `--panorama-face-size` | `<int>` | Resolución por cara/vista |

**Ejemplos:**

```bash
# Detección automática de panoramas
sharp predict -i photos/ -o output/ --panorama auto

# Forzar panorama de 360° con estrategia Ring8
sharp predict -i pano.jpg -o output/ --panorama 360 --panorama-strategy ring8

# Usar CUDA y renderizar vista previa
sharp predict -i input/ -o output/ --device cuda --render
```

---

## Compilar la aplicación de escritorio

Compila una aplicación independiente para macOS:

```bash
bash scripts/bootstrap.sh
source venv/bin/activate
python build_release.py --mode full
```

**Salida:**

- `dist/PhotoSplat3D.app` — Aplicación independiente
- `releases/PhotoSplat3D-*-macOS.zip` — Archivo distributable

---

## Estructura del proyecto

```
ml-sharp/
├── src/sharp/
│   ├── cli/          # Interfaz de línea de comandos (predict, render, gui)
│   ├── gui/          # Aplicación GUI de escritorio
│   ├── models/       # Definiciones del modelo SHARP
│   └── utils/        # Utilidades de I/O, cámara, Gaussiana y renderizado
├── scripts/          # Scripts de configuración y compilación
└── requirements.txt  # Dependencias de Python
```

---

## Privacidad y configuración

- **Configuración local**: `~/.sharp_config.json`
- **Variables de entorno**: Consulta `.env.example` para opciones opcionales
- **Sin telemetría**: No se incluyen datos personales ni puntos de conexión codificados

---

## Contribución

¡Aceptamos contribuciones! Por favor, lee:

- [CONTRIBUTING.md](CONTRIBUTING.md) — Directrices para contribuir
- [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/) — Plantillas de incidencias
- [SECURITY.md](SECURITY.md) — Reporte de vulnerabilidades de seguridad

---

## Investigación y créditos

**Artículo:**  
[Sharp Monocular View Synthesis in Less Than a Second](https://arxiv.org/abs/2512.10685)

**Proyecto principal:**  
<https://apple.github.io/ml-sharp/>

**Renderizado 3D:**  
Potenciado por [MetalSplatter](https://github.com/scier/MetalSplatter) (código abierto en GitHub)

---

## Licencia

Este es un repositorio con múltiples licencias:

- **Contribuciones originales**: [LICENSE](LICENSE) (MIT, aplicable a este fork)
- **Código derivado de Apple**: [LICENSE_UPSTREAM_APPLE](LICENSE_UPSTREAM_APPLE)
- **Pesos del modelo**: [LICENSE_MODEL](LICENSE_MODEL)
- **Reconocimientos de terceros**: [ACKNOWLEDGEMENTS](ACKNOWLEDGEMENTS)

Los encabezados de copyright y licencia de Apple en los archivos fuente deben conservarse en cualquier redistribución.

---

<p align="center">
  Hecho con ❤️ para la comunidad de reconstrucción 3D
</p>
