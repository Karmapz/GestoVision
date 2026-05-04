# GestoVision 🤚

## Descripción

Este repositorio contiene el código fuente de **GestoVision**, un proyecto de visión artificial que detecta gestos de manos en tiempo real a través de la cámara web y despliega un GIF animado según el gesto realizado.

> ⚠️ **Nota importante sobre la versión de Python**
> El proyecto **DEBE ejecutarse con Python 3.10**, ya que algunas de las librerías utilizadas presentan incompatibilidades fuera de esta versión.

## Requisitos de Python

- **Python 3.10.x (obligatorio)**
- No se garantiza compatibilidad con:
  - Python 3.11 o versiones superiores
  - Python 3.9 o versiones anteriores

### Motivo

Las librerías principales del proyecto (`mediapipe`, `opencv-python`) tienen dependencias que generan excepciones de ejecución fuera de Python 3.10. Por esta razón, el branch `main` está validado y soportado únicamente en esta versión.

## Gestos soportados

| Gesto | Resultado |
|---|---|
| Mano izquierda abierta agitándose + mano derecha en puño | 🤿 Scuba Cat |
| Ambas manos abiertas | 🎬 Absolute Cinema |

## Ejemplo de uso

Usando el gestor de proyectos `uv`:

```bash
# Instalar Python 3.10 si aún no está presente
uv python install 3.10

# Crear entorno virtual con esta versión
uv venv --python 3.10

# Activar el entorno
.venv\Scripts\activate        # Windows PowerShell
source .venv/bin/activate     # Linux / Mac

# Instalar dependencias
uv pip install opencv-python mediapipe==0.10.21 imageio

# Correr
uv run main.py
```

Presiona **ESC** para cerrar la aplicación.

## Estructura del proyecto

```
GestoVision/
├── assets/
│   ├── scuba-cat.gif
│   └── cinema.gif
├── main.py
├── requirements.txt
└── README.md
```