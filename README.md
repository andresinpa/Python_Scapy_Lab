# 🕵️ ARP Spoofing Tool (Python + Scapy)

Herramienta desarrollada en Python para realizar ataques de **ARP Spoofing (Man-in-the-Middle)** mediante una interfaz gráfica sencilla usando Tkinter.

> ⚠️ **Uso educativo únicamente.** Este proyecto está diseñado para entornos de laboratorio y pruebas controladas.

---

## 🚀 Características

* 🔍 Obtención automática de:

  * IP del gateway
  * Interfaz de red
  * MAC del atacante
* 📡 Descubrimiento de MAC del objetivo mediante ARP
* 💀 Ejecución de ataque ARP Spoofing en tiempo real
* 🔄 Restauración de la red tras detener el ataque
* 🖥️ Interfaz gráfica amigable (Tkinter)
* ⚙️ Multihilo para ejecución continua del ataque

---

## 🧠 ¿Cómo funciona?

El ataque ARP Spoofing consiste en enviar paquetes ARP falsificados para:

* Engañar al objetivo haciéndole creer que el atacante es el gateway
* Engañar al gateway haciéndole creer que el atacante es el objetivo

Esto permite interceptar tráfico de red (**MITM**).

---

## 📦 Requisitos

* Python 3.x
* Sistema operativo: **Linux (recomendado)**

### Dependencias

```bash
pip install scapy netifaces
```

---
### Problemas en Windows:

* Dificultad para identificar interfaces de red (GUID / Npcap)
* Problemas al capturar respuestas ARP
* Limitaciones de Scapy en capa 2

👉 **Recomendación:** Ejecutar en entornos Linux

---

## ▶️ Ejecución

Ejecutar con privilegios elevados:

```bash
sudo python3 script.py
```

---

## 🖥️ Uso

1. Ejecutar la herramienta
2. Ingresar la IP del objetivo
3. Presionar **"Iniciar Spoofing"**
4. Observar los paquetes enviados en consola
5. Presionar **"Detener Spoofing"** para finalizar
   
---

## 🧪 Escenario de laboratorio recomendado

* Máquina atacante: Kali Linux
* Máquina víctima: VM en la misma red
* Configuración de red:

  * Modo **Bridge**
  * Misma subred (ej: 192.162.1.x)

---

## ⚠️ Disclaimer

Este proyecto es únicamente con fines educativos y de investigación en ciberseguridad.

El uso indebido de esta herramienta puede ser ilegal.
El autor no se hace responsable por el uso inapropiado del código.

---

## 👨‍💻 Autor

Desarrollado por un entusiasta de la ciberseguridad enfocado en:

* Análisis de redes
* Ethical Hacking
* Seguridad informatica

---

## ⭐ Mejoras futuras

* 📡 Captura de tráfico (sniffing)
* 🔐 Filtros de paquetes
* 📊 Visualización de tráfico

---
