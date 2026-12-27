# Servidor de Impresión y Escáner en Red (Raspberry Pi 3 Model B + HP LaserJet Professional M1132 MFP)

Este manual reúne todo el proceso paso a paso para configurar una **Raspberry Pi 3 Model B** (`pi-printer`) con **Raspberry Pi OS Lite (Debian 13 Trixie, 32-bit, kernel 6.18)** como servidor inalámbrico de impresión y escaneo para una impresora multifunción **HP LaserJet Professional M1132 MFP** (USB ID `03f0:042a`), incorporando tanto la guía detallada original como los ajustes reales aplicados en tu sistema (`network-config`, IP fija `125.125.125.11`, perfiles `MIWIFI` y `24G`, correcciones USB/HPLIP para Debian 13, compilación de AirSane, soporte para macOS/Windows/Lubuntu/Android, limitación de logs en RAM y limpieza de la microSD).

---

## 1. Hardware Recomendado

* **Placa:** Raspberry Pi 3 Model B (no requiere disipador para este uso ligero).
* **Tarjeta microSD:** SanDisk High Endurance 32 GB (Clase 10, U3, V30) o equivalente diseñada para escritura continua 24/7.
* **Alimentación:** Fuente oficial Raspberry Pi 27W USB-C (5.1V) con adaptador USB-C hembra a microUSB macho, o fuente oficial microUSB 5.1V 2.5A.
* **Conexión impresora:** Cable USB tipo A a tipo B conectado de la HP M1132 a la Raspberry Pi.

---

## 2. Preparación de la microSD y Precarga de las 2 Redes Wi-Fi

Para no necesitar monitor, teclado ni cable Ethernet en ningún momento, dejamos precargadas ambas redes Wi-Fi y el acceso SSH antes del primer arranque.

> **Aviso importante:** La Raspberry Pi 3 Model B solo soporta redes Wi-Fi de **2.4 GHz** y seguridad **WPA2-PSK** (no soporta bandas de 5 GHz ni WPA3 exclusivo). Asegúrate de usar el SSID de 2.4 GHz en ambos routers.

### 2.1. Grabar el sistema operativo con Raspberry Pi Imager
1. Descarga e instala **Raspberry Pi Imager** en tu ordenador e inserta la tarjeta microSD.
2. En **Dispositivo**, selecciona **Raspberry Pi 3**.
3. En **Sistema Operativo**, entra en **Raspberry Pi OS (other)** y elige **Raspberry Pi OS Lite (32-bit)** (*A port of Debian with no desktop environment*).
4. En **Almacenamiento**, selecciona tu tarjeta microSD.
5. Pulsa **Siguiente** y selecciona **Editar ajustes** (*Edit Settings*):
   * **Pestaña General:**
     * **Nombre de equipo (Hostname):** `pi-printer`
     * **Usuario y contraseña:** crea tu usuario (`pi`) y tu contraseña.
     * **Configurar LAN inalámbrica:** introduce el **SSID** y la **contraseña** de tu primera red Wi-Fi (`MIWIFI`).
     * **País de la LAN inalámbrica:** `ES`
     * **Configuración regional:** Zona horaria `Europe/Madrid`, teclado `es`.
   * **Pestaña Servicios:**
     * Activa **Habilitar SSH** y marca **Usar autenticación por contraseña**.
6. Guarda los ajustes y pulsa **Sí** para grabar la tarjeta.

### 2.2. Añadir la segunda red Wi-Fi de forma nativa (`network-config`)
En las versiones actuales de Raspberry Pi OS (base Debian Bookworm/Trixie con `cloud-init`), la forma más limpia y fiable de precargar las dos redes Wi-Fi antes de arrancar es editar el archivo **`network-config`** en la partición **`bootfs`**.

1. Al terminar la grabación, desconecta y vuelve a conectar la microSD en tu ordenador. Se montará la partición **`bootfs`** (en macOS en `/Volumes/bootfs`).
2. Abre **`network-config`** con un editor de texto plano (o desde la Terminal en macOS) y asegúrate de incluir ambas redes respetando estrictamente los espacios de indentación YAML (sin tabuladores):

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: true
      optional: true
  wifis:
    wlan0:
      dhcp4: true
      regulatory-domain: "ES"
      access-points:
        "WIFI_1":
          password: "TU_CONTRASEÑA_WIFI_1"
        "WIFI_2":
          password: "TU_CONTRASEÑA_WIFI_2"
      optional: true
```

3. Guarda el archivo y expulsa la tarjeta microSD de forma segura (en macOS: `diskutil eject /Volumes/bootfs`).

---

## 3. Primer Arranque, Localización y Configuración de IP Fija

1. Inserta la microSD en la Raspberry Pi 3 y conecta la fuente de alimentación.
2. Espera **2 minutos** a que complete el primer arranque y se conecte al Wi-Fi.
3. Abre una terminal en tu ordenador y conéctate por SSH:
   ```bash
   ssh pi@pi-printer.local
   ```
   *(Nota: La primera vez que conectes por SSH te preguntará `Are you sure you want to continue connecting (yes/no/[fingerprint])?`; escribe la palabra completa **`yes`** y pulsa Enter).*

### 3.1. Qué hacer si no responde por nombre (`pi-printer.local`)
Puedes localizar la IP asignada por el router de cualquiera de estas formas:
* **En macOS (Terminal):**
  ```bash
  dns-sd -B _ssh._tcp local.
  # O buscando la dirección MAC de Raspberry Pi en la red:
  arp -a | grep -iE "b8:27:eb|dc:a6:32|e4:5f:01"
  ```
* **En Windows / Lubuntu (Terminal):**
  ```bash
  arp -a
  ```
  *(Busca una dirección MAC que empiece por `b8-27-eb`, `dc-a6-32` o `e4-5f-01`).*
* **En Android:** Usa la app gratuita **Fing** para escanear la red local.

### 3.2. Configurar IP fija y desactivar ahorro de energía Wi-Fi en ambas redes
Comprueba los nombres exactos de los perfiles generados por Netplan y la puerta de enlace (*gateway*) de tu router:

```bash
nmcli connection show
ip route | grep default
```

Asigna la IP fija (en tu red `125.125.125.11/24` con puerta de enlace `125.125.125.1`) y desactiva el modo ahorro de energía Wi-Fi (`powersave 2`) para evitar que la Raspberry Pi parezca desconectada tras periodos de inactividad:

```bash
# 1. Perfil Wi-Fi principal (MIWIFI)
sudo nmcli connection modify "netplan-wlan0-WIFI_1" ipv4.addresses 125.125.125.11/24 ipv4.gateway 125.125.125.1 ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual
sudo nmcli connection modify "netplan-wlan0-WIFI_1" 802-11-wireless.powersave 2

# 2. Perfil Wi-Fi secundario (24G) - ajusta el rango si el segundo router usa otra subred
sudo nmcli connection modify "netplan-wlan0-WIFI_2" ipv4.addresses 125.125.125.11/24 ipv4.gateway 125.125.125.1 ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual
sudo nmcli connection modify "netplan-wlan0-WIFI_2" 802-11-wireless.powersave 2

# 3. Aplicar los cambios en la conexión activa actual
sudo nmcli connection up "netplan-wlan0-WIFI_1"
```

*(Al ejecutar `nmcli connection up`, la sesión SSH se congelará al cambiar la IP; pulsa `Ctrl + C` y vuelve a entrar con `ssh pi@125.125.125.11`).*

---

## 4. Instalación del Servidor de Impresión (CUPS + Plugin HP M1132)

La **HP LaserJet Professional M1132 MFP** (USB ID `03f0:042a`) requiere obligatoriamente el paquete `hplip` y su **plugin propietario de HP** para poder imprimir y escanear. En **Debian 13 (Trixie) / kernel 6.18** es además imprescindible aplicar un ajuste de permisos USB y bloquear el módulo `usblp` antes de ejecutar el asistente.

1. Actualiza el sistema e instala los paquetes base (en Debian 13 se instala `hplip 3.22.10`):
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install cups hplip avahi-daemon python3-pyqt5 -y
   ```

2. **Desbloqueo del puerto USB y permisos (corrección crítica para Debian 13 / kernel 6.18):**
   En Debian 13 con kernel 6.18, el módulo `usblp` secuestra la impresora y provoca el error `Unable to communicate with device (code=12)`. Bloquéalo permanentemente, añade una regla `udev` explícita para el dispositivo `03f0:042a` y añade tu usuario a los grupos `lp`, `lpadmin` y `scanner`:
   ```bash
   # Descargar usblp en caliente y bloquearlo para futuros arranques
   sudo modprobe -r usblp || true
   echo "blacklist usblp" | sudo tee /etc/modprobe.d/blacklist-usblp.conf

   # Permisos USB explícitos para HP LaserJet Professional M1132 MFP (03f0:042a)
   echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="03f0", ATTR{idProduct}=="042a", MODE="0666", GROUP="lp"' | sudo tee /etc/udev/rules.d/99-hp-m1132.rules

   # Añadir el usuario pi a los grupos de impresión y escaneo
   sudo usermod -a -G lp,lpadmin,scanner pi

   # Recargar y aplicar reglas udev
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
   *(Cierra y vuelve a abrir la sesión SSH para que los nuevos grupos se apliquen correctamente. Con la impresora encendida y conectada por USB, puedes confirmar que HPLIP la ve ejecutando `sudo hp-probe -b usb`).*

3. **Abre el acceso remoto y la compartición en CUPS:**
   ```bash
   sudo cupsctl --remote-admin --remote-any --share-printers
   sudo systemctl restart cups
   ```

4. **Ejecuta el asistente de HP con la impresora conectada por USB y encendida:**
   ```bash
   sudo hp-setup -i
   ```
   Sigue los pasos interactivos en consola:
   * **Tipo de conexión:** escribe `0` (USB) y pulsa `Enter`.
   * **Selección de impresora:** confirma tu `HP LaserJet Professional M1132 MFP`.
   * **Descarga del plugin (*Plug-in installation*):** escribe `d` (*Download and install plug-in*) y pulsa `Enter`.
   * **Licencia:** escribe `y` para aceptar los términos.
   * **Nombre de la impresora:** escribe un nombre limpio sin espacios, por ejemplo `HP_M1132`, y confirma el resto de opciones por defecto.

   > **Si la descarga automática del plugin falla o se queda al 0%:** instala el plugin propietario de forma manual descargando la versión correspondiente (`3.22.10` en Debian 13) desde **OpenPrinting** y apuntando `hp-plugin` al archivo local:
   > ```bash
   > cd ~
   > wget https://www.openprinting.org/download/printdriver/auxfiles/HP/plugins/hplip-3.22.10-plugin.run
   > wget https://www.openprinting.org/download/printdriver/auxfiles/HP/plugins/hplip-3.22.10-plugin.run.asc
   > sudo hp-plugin -i
   > ```
   > En el asistente de `hp-plugin -i`, elige la opción **`p`** (*Specify a path to the plugin file*), indica la ruta del archivo `hplip-3.22.10-plugin.run` descargado y acepta la licencia (`y`). Después borra los dos archivos temporales (`rm -f ~/hplip-3.22.10-plugin.run*`).

5. **Verificar que la impresora esté compartida en red:**
   * **Por terminal (comprueba el nombre exacto de la cola y activa `printer-is-shared=true`):**
     ```bash
     lpstat -p -d
     # Sustituye HP_M1132 si tu cola se llama HP_LaserJet_Professional_M1132_MFP
     sudo lpadmin -p HP_M1132 -o printer-is-shared=true
     lpoptions -p HP_M1132 | grep -o 'printer-is-shared=[^ ]*'
     ```
   * **Desde el navegador:**
     * Entra en `https://125.125.125.11:631` (acepta la advertencia de seguridad del certificado autofirmado).
     * Ve a la pestaña **Printers** y haz clic en **HP_M1132** (o `HP_LaserJet_Professional_M1132_MFP`).
     * En el desplegable **Administration**, selecciona **Modify Printer** (introduce tu usuario `pi` y contraseña).
     * Pulsa **Continue** en las dos primeras pantallas; en la tercera, asegúrate de que la casilla **Share This Printer** esté marcada y pulsa **Continue > Modify Printer**.

---

## 5. Instalación del Escáner en Red (SANE + AirSane)

Con **AirSane**, la Raspberry Pi publica el escáner USB de tu HP M1132 usando el protocolo estándar **eSCL / AirScan**, compatible de forma nativa con macOS, Windows, Lubuntu y Android sin instalar controladores propietarios en cada equipo.

1. Instala las dependencias de compilación y SANE:
   ```bash
   sudo apt install sane-utils libsane-dev libjpeg-dev libpng-dev libusb-1.0-0-dev libavahi-client-dev git cmake g++ -y
   ```

2. Descarga, compila e instala AirSane:
   ```bash
   cd ~
   URL="https://github.com"; git clone "${URL}/SimulPiscator/AirSane.git"
   cd AirSane && mkdir build && cd build
   cmake .. && make
   sudo make install
   ```

3. Habilita e inicia el servicio AirSane y limpia los archivos temporales de compilación:
   ```bash
   sudo systemctl enable --now airsaned
   cd ~ && rm -rf AirSane
   ```

4. Con la impresora conectada por USB, comprueba que SANE detecta el escáner y verifica los servicios en conjunto:
   ```bash
   scanimage -L
   sudo systemctl restart cups airsaned avahi-daemon
   systemctl is-active cups airsaned avahi-daemon
   ```
   *(El comando `scanimage -L` debe mostrar `device 'hpaio:/usb/HP_LaserJet_Professional_M1132_MFP?serial=...'` y `systemctl is-active` debe devolver `active` tres veces).*

---

## 6. Optimización de Logs y Limpieza de la Tarjeta microSD

Para evitar que los archivos de registro (*logs*) llenen la tarjeta o provoquen desgaste prematuro por escritura continua 24/7, limitamos su tamaño y movemos los logs del sistema a la memoria RAM.

### 6.1. Limitar `journald` (50 MB máx. / 7 días) y pasarlo a RAM
```bash
sudo mkdir -p /etc/systemd/journald.conf.d
cat << 'EOF' | sudo tee /etc/systemd/journald.conf.d/00-limit-logs.conf
[Journal]
Storage=volatile
RuntimeMaxUse=50M
MaxRetentionSec=7day
EOF
sudo systemctl restart systemd-journald
```

### 6.2. Limitar los registros de impresión de CUPS (10 MB máx.)
```bash
sudo cupsctl MaxLogSize=10485760
sudo systemctl restart cups
```

### 6.3. Limpieza de caché y paquetes innecesarios
Ejecuta este comando para eliminar dependencias huérfanas, borrar los instaladores `.deb` descargados y liberar espacio en la microSD:
```bash
sudo apt purge cmake libsane-dev libjpeg-dev libpng-dev libusb-1.0-0-dev libavahi-client-dev -y
sudo apt autoremove --purge -y && sudo apt clean && sudo journalctl --vacuum-time=7d
```

Puedes comprobar el espacio libre disponible en cualquier momento ejecutando:
```bash
df -h /
```

---

## 7. Conexión desde tus Dispositivos

### 7.1. macOS
* **Imprimir:**
  1. Ve a **Ajustes del Sistema > Impresoras y escáneres**.
  2. Haz clic en **Añadir impresora, escáner o fax...** y selecciona **HP_M1132** (aparecerá como tipo *Bonjour* / *AirPrint*).
* **Escanear:**
  1. Abre la aplicación nativa **Captura de Imagen** (o pulsa *Abrir escáner* desde los ajustes de la impresora).
  2. Selecciona tu HP M1132 en la sección *Compartidos* de la barra lateral izquierda.

### 7.2. Windows 10 / 11
* **Imprimir:**
  1. Abre **Configuración > Bluetooth y dispositivos > Impresoras y escáneres**.
  2. Haz clic en **Agregar dispositivo** y selecciona `HP_M1132 @ pi-printer`.
* **Escanear:**
  1. Abre la aplicación **Escáner de Windows** (gratuita en Microsoft Store si no está preinstalada).
  2. Detectará automáticamente el escáner en red listo para guardar en PDF o JPG.

### 7.3. Lubuntu
* **Imprimir:**
  * Gracias a `avahi-daemon`, la impresora aparecerá automáticamente en el cuadro de diálogo al pulsar **Imprimir** en cualquier programa.
  * Para fijarla de forma permanente: abre **Preferencias > Configuración de impresoras** (`system-config-printer`), pulsa **Añadir**, despliega **Impresora de red** y selecciona la HP M1132 detectada.
* **Escanear:**
  1. Instala el soporte AirScan y la herramienta de escaneo en tu equipo con Lubuntu:
     ```bash
     sudo apt install sane-airscan simple-scan -y
     ```
  2. Abre **Escáner de documentos** (*Document Scanner*) desde el menú de aplicaciones y selecciona tu HP M1132 en red.

### 7.4. Teléfono Móvil Android
* **Imprimir:**
  1. Ve a **Ajustes > Conexiones > Más ajustes de conexión > Impresión > Servicio de impresión predeterminado** y comprueba que esté activado.
  2. Al abrir cualquier documento, web o foto y pulsar **Compartir > Imprimir**, aparecerá tu **HP_M1132** disponible en el Wi-Fi *(alternativa gratuita: **Mopria Print Service** en Google Play)*.
* **Escanear:**
  1. Descarga e instala la aplicación gratuita **Mopria Scan** desde Google Play.
  2. Abre la app conectado al mismo Wi-Fi; detectará automáticamente el escáner de la HP M1132 y te permitirá guardar los documentos en PDF o imagen directamente en el teléfono.

---

## 8. Mantenimiento, Accesos Web y Cambio entre Sitios

* **Apagado seguro antes de trasladar la Raspberry Pi:**
  Nunca desconectes el cable de corriente directamente. Ejecuta siempre por SSH:
  ```bash
  sudo shutdown -h now
  ```
  Espera unos **15 segundos** hasta que el LED verde de actividad deje de parpadear antes de desenchufar.
* **Encendido en la nueva ubicación:**
  Enciende primero la impresora HP M1132 y después conecta la alimentación de la Raspberry Pi. En aproximadamente 45 segundos se conectará automáticamente a la red Wi-Fi guardada de ese lugar con su IP fija (`125.125.125.11`) y quedará operativa para todos tus dispositivos.
* **Paneles web de administración:**
  * **CUPS (gestión de impresora y cola):** `https://125.125.125.11:631`
  * **AirSane (estado del escáner en red):** `http://125.125.125.11:8090`
