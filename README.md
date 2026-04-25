# 🎮 Servidor de Minecraft en Raspberry Pi con bot de Telegram

Guía completa para instalar un servidor de Minecraft Java Edition en una Raspberry Pi, automatizarlo con systemd, crear una red WiFi propia para jugar en cualquier lugar, exponerlo a Internet de forma gratuita y controlarlo remotamente desde Telegram.

---

## 🧩 Requisitos previos

| Componente | Detalle |
|---|---|
| Hardware | Raspberry Pi 4 o 5, modelo B (recomendado: 8 GB de RAM) |
| Almacenamiento | microSD o SSD (mínimo 16 GB; en esta guía, microSD de 128 GB) |
| Sistema operativo | Raspberry Pi OS Lite (con o sin entorno gráfico) |
| Conectividad | Conexión a Internet + acceso SSH habilitado |
| Software | Java 21, Python 3, cuenta de Telegram |

---

## ⚙️ Parte 1: Instalar el servidor de Minecraft Java

### 1. Actualiza el sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Instala Java

La versión de Java requerida depende de la versión de Minecraft. Puedes consultarlo en la [wiki oficial](https://minecraft.wiki/w/Tutorial:Setting_up_a_Java_Edition_server#Version_requirements). Para Minecraft 1.21+, se necesita **Java 21**:

```bash
sudo apt install openjdk-21-jdk -y
java -version
```

### 3. Crea un usuario dedicado

Por seguridad, el servidor correrá bajo un usuario sin privilegios:

```bash
sudo adduser --disabled-login mcserver
sudo -u mcserver bash
```

### 4. Crea la carpeta del servidor

```bash
mkdir ~/minecraft && cd ~/minecraft
```

### 5. Descarga el servidor oficial

Obtén el enlace de descarga desde la [web oficial de Mojang](https://www.minecraft.net/en-us/download/server) o, para versiones antiguas, desde [mcversions.net](https://mcversions.net). Por ejemplo, para 1.21.1:

```bash
wget https://piston-data.mojang.com/v1/objects/64bb6d763bed0a9f1d632ec347938594144943ed/server.jar
```

> ⚠️ El hash del enlace cambia con cada versión. Asegúrate de usar el correspondiente a la versión que quieras instalar.

### 6. Acepta el EULA

El servidor no arrancará sin aceptar primero el acuerdo de licencia:

```bash
echo "eula=true" > eula.txt
```

### 7. Inicia el servidor por primera vez

```bash
java -Xmx2G -Xms1G -jar server.jar nogui
```

> 💡 Ajusta `-Xmx` (RAM máxima) y `-Xms` (RAM mínima) según el modelo de tu Raspberry Pi. Para 8 GB de RAM, puedes usar `-Xmx4G -Xms2G`.

### 8. Conéctate al servidor

Ejecuta el cliente de Minecraft en la **misma versión que el servidor** y conéctate desde la misma red local. Para conocer la IP de la Raspberry Pi:

```bash
ip a
```

Busca la dirección bajo la interfaz `eth0` (cable) o `wlan0` (WiFi), con formato `192.168.x.x`.

---

## 🛠️ Parte 2: Automatización con systemd

En lugar de iniciar el servidor manualmente cada vez, lo registramos como un servicio del sistema.

### 1. Crea el archivo de servicio

Sal de la sesión del usuario `mcserver` si es necesario (`exit`) y crea el servicio como root:

```bash
sudo nano /etc/systemd/system/mcserver.service
```

Pega el siguiente contenido:

```ini
[Unit]
Description=Minecraft Server
After=network.target

[Service]
Type=simple
User=mcserver
WorkingDirectory=/home/mcserver/minecraft
ExecStart=/usr/bin/java -Xmx2G -Xms1G -jar server.jar nogui
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 2. Activa e inicia el servicio

```bash
sudo systemctl daemon-reload
sudo systemctl enable mcserver
sudo systemctl start mcserver
```

### 3. Verifica que está funcionando

```bash
sudo systemctl status mcserver
```

Deberías ver `active (running)` en verde.

---

## 📡 Parte 3: Crear red WiFi propia (hotspot) con nmtui

Esta parte convierte la Raspberry Pi en un **punto de acceso WiFi** al que los jugadores se conectan directamente, sin necesidad de un router externo. Es ideal para partidas en cualquier lugar: un viaje, un aula, un evento.

Se usará **NetworkManager** y su interfaz visual en terminal (`nmtui`), que viene instalada por defecto en Raspberry Pi OS Bookworm y es mucho más sencilla que configurar `hostapd` y `dnsmasq` manualmente.

> ℹ️ La Raspberry Pi usará su chip WiFi (`wlan0`) para el hotspot. Si además la conectas por cable Ethernet (`eth0`) a un router, NetworkManager compartirá automáticamente esa conexión a Internet con los jugadores WiFi.

### 1. Asegúrate de que NetworkManager está activo

En Raspberry Pi OS Bookworm, NetworkManager ya viene instalado. Verifícalo:

```bash
sudo systemctl status NetworkManager
```

Si no estuviera instalado o activo:

```bash
sudo apt install network-manager -y
sudo systemctl enable NetworkManager --now
```

### 2. Crea el hotspot con nmtui

Lanza la interfaz visual:

```bash
sudo nmtui
```

Dentro del menú interactivo, navega con las flechas del teclado y confirma con `Enter`:

1. Selecciona **"Edit a connection/Modificar una conexión"** → **"Add/Añadir"**.
2. En el tipo de conexión elige **"Wi-Fi"** y pulsa `Enter`.
3. Rellena los campos:

| Campo | Valor |
|---|---|
| **Profile name** | `Hotspot-Minecraft` (nombre interno, el que quieras) |
| **SSID** | `MinecraftServer` (nombre visible de la red WiFi) |
| **Mode** | `Access Point` |
| **Band** | `Automatico` |
| **Security** | `WPA & WPA2 Personal` |
| **Password** | Tu contraseña (mínimo 8 caracteres) |

4. Baja hasta **"IPv4 Configuration"** y cámbiala de `Automatic` a **`Shared/Compartido`**. Esto hace que NetworkManager asigne IPs a los clientes automáticamente y, si hay Internet por Ethernet, lo comparta también.
5. Selecciona **"OK"** para guardar.

Pulsa `Esc` para volver al menú principal.

### 3. Activa el hotspot

De vuelta en el menú principal de `nmtui`:

1. Selecciona **"Activate a connection"**.
2. Busca el perfil `Hotspot-Minecraft` y pulsa `Enter` para activarlo (aparecerá un asterisco `*` cuando esté activo).
3. Pulsa `Esc` y luego **"Quit"** para salir.

También puedes activarlo directamente desde la terminal sin entrar en `nmtui`:

```bash
sudo nmcli connection up Hotspot-Minecraft
```

### 4. Haz que el hotspot arranque automáticamente al iniciar

```bash
sudo nmcli connection modify Hotspot-Minecraft connection.autoconnect yes
```

A partir de ahora, cada vez que arranque la Raspberry Pi la red WiFi se creará sola.

### 5. Comprueba que el hotspot está activo

```bash
nmcli device status
```

Deberías ver `wlan0` con el estado `connected` y el nombre `Hotspot-Minecraft`.

Para ver la IP que tiene la Raspberry Pi en el hotspot (la que usarán los jugadores para conectarse):

```bash
ip a show wlan0
```

NetworkManager suele asignar la `10.42.0.1` por defecto en modo `Shared`.

### 6. Desactiva la verificación de cuentas de Mojang

Como el hotspot puede no tener acceso a Internet, es necesario desactivar la autenticación online para que los jugadores puedan entrar:

```bash
nano /home/mcserver/minecraft/server.properties
```

Cambia:

```properties
online-mode=false
```

> ⚠️ Con esta opción cualquier jugador puede entrar con cualquier nombre de usuario. Úsalo solo en redes de confianza.

```bash
sudo systemctl restart mcserver
```

### 7. Cómo conectarse

1. Los jugadores se conectan a la red WiFi **MinecraftServer** con la contraseña configurada.
2. En el cliente de Minecraft → **Multijugador** → **Añadir servidor**.
3. Dirección del servidor: `10.42.0.1` (puerto por defecto: `25565`).

---

## 🌍 Parte 4: Acceso remoto gratuito con dirección web permanente

Con esta parte cualquier persona con Internet podrá unirse al servidor desde **cualquier lugar del mundo**, sin tocar el router, sin abrir puertos y sin pagar nada, usando **[playit.gg](https://playit.gg)**, un servicio de túnel gratuito diseñado específicamente para servidores de juegos.

> ✅ playit.gg es completamente gratuito. El plan gratuito incluye una dirección permanente del tipo `algo.mc.ply.gg` y es más que suficiente para grupos de amigos.

### 1. Descarga e instala el agente de playit.gg

```bash
curl -SsL https://playit-cloud.github.io/ppa/key.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/playit.gpg > /dev/null
echo "deb [signed-by=/etc/apt/trusted.gpg.d/playit.gpg] https://playit-cloud.github.io/ppa/data ./" | sudo tee /etc/apt/sources.list.d/playit-cloud.list
sudo apt update
sudo apt install playit -y
```

### 2. Inicia el agente y regístralo

```bash
playit
```

Al ejecutarlo por primera vez, aparecerá un mensaje con una **URL de activación** como esta:

```
Visit to setup: https://playit.gg/claim/XXXXXXXXXXXXXXXXXX
```

Ábrela en el navegador, crea una cuenta gratuita (o inicia sesión) y sigue los pasos para vincular el agente.

### 3. Crea un túnel para Minecraft

Una vez registrado el agente, en el panel de playit.gg:

1. Ve a **Tunnels** → **Add Tunnel**.
2. Tipo de juego: **Minecraft Java**.
3. Puerto local: `25565` (el puerto por defecto de Minecraft).
4. Confirma y copia la dirección que te asignen, con este formato: `algo.mc.ply.gg:25565`.

Esa es la dirección que compartirás con tus amigos. **Es permanente**, no cambia aunque reinicies la Raspberry Pi.

### 4. Ejecuta playit como servicio systemd

Al instalarlo con `apt` se crea automaticamente el servicio.

Actívalo:

```bash
sudo systemctl start playit
```

Configuralo igual que en el paso 2 con:

```bash
playit setup
```


### 5. Cómo conectarse desde cualquier lugar

1. Abre Minecraft → **Multijugador** → **Añadir servidor**.
2. Dirección: la que te asignó playit.gg, por ejemplo `algo.mc.ply.gg:25565`.
3. ¡Listo! No se necesita ninguna configuración adicional en el router.

> 💡 Para jugar desde fuera sin verificación de cuenta de Mojang, también debes tener `online-mode=false` en `server.properties` (ver Parte 3, paso 7).

---

## 🤖 Parte 5: Control del servidor con un bot de Telegram

### 1. Crea tu bot en Telegram

1. Abre [@BotFather](https://t.me/BotFather) en Telegram.
2. Escribe `/newbot` y sigue las instrucciones (nombre y nombre de usuario).
3. Copia el **token del bot** que te proporcionará; lo necesitarás en el siguiente paso.

Para obtener tu **ID de usuario de Telegram**, escríbele a [@userinfobot](https://t.me/userinfobot).

---

### 2. Instala las dependencias de Python

```bash
sudo apt install python3 python3-pip -y
sudo apt install python3-python-telegram-bot
```

---

### 3. Crea el script del bot

```bash
nano /home/mcserver/mcbot.py
```

Pega el siguiente script. Reemplaza `TU_TOKEN_AQUI` con el token de tu bot y `123456789` con tu ID de Telegram:

```python
import subprocess
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

TOKEN = "TU_TOKEN_AQUI"
AUTHORIZED_USER_ID = 123456789  # Tu ID de Telegram

SERVICE = "mcserver"  # Nombre del servicio systemd


def is_authorized(update: Update) -> bool:
    return update.effective_user.id == AUTHORIZED_USER_ID


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_authorized(update):
        await update.message.reply_text("⛔ No tienes permiso para usar este bot.")
        return
    await update.message.reply_text(
        "✅ Bot conectado al servidor Minecraft.\n\n"
        "Comandos disponibles:\n"
        "/status — Estado del servidor\n"
        "/on — Iniciar servidor\n"
        "/off — Detener servidor\n"
        "/restart — Reiniciar servidor"
    )


async def status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_authorized(update):
        await update.message.reply_text("⛔ No tienes permiso para usar este bot.")
        return
    result = subprocess.run(
        ["systemctl", "is-active", SERVICE], capture_output=True, text=True
    )
    if result.stdout.strip() == "active":
        await update.message.reply_text("🟢 El servidor está en ejecución.")
    else:
        await update.message.reply_text("🔴 El servidor está detenido.")


async def start_server(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_authorized(update):
        await update.message.reply_text("⛔ No tienes permiso para usar este bot.")
        return
    subprocess.run(["sudo", "systemctl", "start", SERVICE])
    await update.message.reply_text("🚀 Servidor iniciado.")


async def stop_server(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_authorized(update):
        await update.message.reply_text("⛔ No tienes permiso para usar este bot.")
        return
    subprocess.run(["sudo", "systemctl", "stop", SERVICE])
    await update.message.reply_text("🛑 Servidor detenido.")


async def restart_server(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_authorized(update):
        await update.message.reply_text("⛔ No tienes permiso para usar este bot.")
        return
    subprocess.run(["sudo", "systemctl", "restart", SERVICE])
    await update.message.reply_text("♻️ Servidor reiniciado.")


app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("status", status))
app.add_handler(CommandHandler("on", start_server))
app.add_handler(CommandHandler("off", stop_server))
app.add_handler(CommandHandler("restart", restart_server))

app.run_polling()
```

Guarda con `CTRL+O` y cierra con `CTRL+X`.

---

### 4. Permite al bot ejecutar `systemctl` sin contraseña

```bash
sudo visudo
```

Añade al final del archivo:

```
mcserver ALL=NOPASSWD: /bin/systemctl start mcserver, /bin/systemctl stop mcserver, /bin/systemctl restart mcserver, /bin/systemctl is-active mcserver
```

---

### 5. Ejecuta el bot como servicio systemd

```bash
sudo nano /etc/systemd/system/mcbot.service
```

Contenido:

```ini
[Unit]
Description=Minecraft Telegram Bot
After=network.target

[Service]
User=mcserver
WorkingDirectory=/home/mcserver
ExecStart=/usr/bin/python3 /home/mcserver/mcbot.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Actívalo:

```bash
sudo systemctl daemon-reload
sudo systemctl enable mcbot
sudo systemctl start mcbot
```

---

## 📱 Parte 6: Referencia de comandos de Telegram

| Comando | Descripción |
|---|---|
| `/start` | Confirmar conexión y ver ayuda |
| `/status` | Saber si el servidor está activo |
| `/on` | Iniciar el servidor |
| `/off` | Detener el servidor |
| `/restart` | Reiniciar el servidor |

---

## 🔍 Resolución de problemas frecuentes



| Síntoma | Posible causa | Solución |
|---|---|---|
| El servidor no arranca | Java no instalado o versión incorrecta | `java -version` y reinstala si es necesario |
| No puedo conectarme por LAN | IP incorrecta o firewall activo | Verifica con `ip a` y comprueba `ufw status` |
| El bot no responde | Token incorrecto o bot no iniciado | Revisa el token y `systemctl status mcbot` |
| Error de autenticación al unirse | `online-mode=true` sin Internet | Cambia a `online-mode=false` en `server.properties` |
| `pip3 install` falla | Restricción de entorno gestionado | Usa el flag `--break-system-packages` |
| La red WiFi del hotspot no aparece | NetworkManager no está activo o el perfil no está activado | `systemctl status NetworkManager` y `nmcli connection up Hotspot-Minecraft` |
| Los clientes WiFi no obtienen IP | El perfil no está en modo `Shared` | Edita la conexión en `nmtui` y cambia IPv4 a `Shared` |
| El túnel de playit.gg no conecta | Agente no registrado o servicio caído | `systemctl status playit` y comprueba en el panel de playit.gg |
| La dirección `minecraft.local` no resuelve | dnsmasq no responde o cliente no usa su DNS | Usa la IP directa `192.168.100.1` como alternativa |
| La red aparece pero dice que no se puede conectar | Linux bloquea las frecuencias de radio hasta que confirmas en qué país estás. | Ejecuta `sudo raspi-config` `Localisation Options` > `WLAN Country` > `ES Spain` |