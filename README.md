# 🌐 Servidor Web TCP Básico en Python

Un servidor web minimalista construido desde cero utilizando la librería estándar `socket` de Python. Este proyecto tiene como objetivo demostrar cómo funcionan las conexiones TCP (como el *3-way handshake*) y el protocolo HTTP a bajo nivel sin utilizar frameworks externos.

## 📋 Características

* **Conexión TCP pura:** Utiliza `socket.AF_INET` (IPv4) y `socket.SOCK_STREAM` (TCP).
* **Reutilización de dirección:** Configurado con `SO_REUSEADDR` para evitar errores de puerto ocupado al reiniciar el servidor rápidamente.
* **Respuesta HTTP manual:** Construye y envía encabezados HTTP (`200 OK`) junto con contenido HTML básico directamente al navegador.
* **Registro en consola:** Muestra en tiempo real la conexión del cliente y la solicitud HTTP recibida.

## 🛠️ Requisitos

* **Python 3.x** instalado en tu sistema.
* No requiere librerías externas (solo utiliza el módulo nativo `socket`).

## 🚀 Instalación y Uso

1. **Clona o descarga este repositorio** (o guarda el código en un archivo llamado `servidor.py`).
2. **Abre tu terminal** y navega hasta la carpeta donde guardaste el archivo.
3. **Ejecuta el servidor:**
   ```bash
