# Guía: identificar y probar el puerto UART

## Qué placa conectar

- **TX** envía los paquetes por Wi-Fi.
- **RX** captura CSI y envía las líneas `CSI_DATA,...` por UART0.
- El visor Python debe abrir el puerto serie del **RX**, no el del TX.
- UART0 está configurado a **921600 baudios** en ambos proyectos.

La configuración UART está en [`sdkconfig.defaults`](./sdkconfig.defaults) para el TX y en [`sdkconfig.defaults`](../Wifi_Receiver/sdkconfig.defaults) para el RX. Usa la extensión ESP-IDF de VS Code para compilar y flashear el proyecto correspondiente.

## 1. Listar los puertos

Conecta solo la placa RX y ejecuta:

```bash
ls -l /dev/serial/by-id/
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

Los nombres estables de `/dev/serial/by-id/` son preferibles a `/dev/ttyUSB0` o `/dev/ttyACM0`, que pueden cambiar al reconectar.

Para ver qué dispositivo aparece al conectar o desconectar la placa:

```bash
dmesg -w
```

Pulsa `Ctrl+C` para salir. Si el sistema deniega el acceso, prueba `sudo dmesg -w`.

## 2. Identificar si es UART o USB-JTAG

Sustituye el puerto por el que encontraste:

```bash
udevadm info --query=property --name=/dev/ttyUSB0 \
  | grep -E '^(ID_VENDOR|ID_MODEL|ID_SERIAL)='
```

- Un puente USB-UART suele aparecer como `/dev/ttyUSB*` y puede identificarse como CP210x, CH340 o similar.
- El USB nativo Serial/JTAG de Espressif suele aparecer como `USB_JTAG_serial_debug_unit` y `/dev/ttyACM*`. Ese no es el puente UART0.

En esta máquina se detectó `/dev/ttyACM0` como `Espressif_USB_JTAG_serial_debug_unit`. Para el RX configurado con salida UART0, busca el puerto del puente USB-UART. Si no aparece ningún puerto UART, revisa que estés usando el conector correcto de la placa y un cable USB con datos.

## 3. Comprobar la salida del RX

Activa el entorno del visor:

```bash
cd /home/adiosa/Wifi_Receiver
source .venv/bin/activate
python -m serial.tools.list_ports -v
```

Sustituye `/dev/ttyUSB0` por el puerto UART identificado y abre un monitor serie:

```bash
python -m serial.tools.miniterm /dev/ttyUSB0 921600
```

Deberías ver líneas que empiezan por `CSI_DATA,`. Sal con `Ctrl+]` antes de abrir el visor: el monitor serie y el visor no pueden usar el mismo puerto simultáneamente.

## 4. Abrir el visor CSI

Con el RX conectado al puerto UART correcto y el TX enviando paquetes:

```bash
cd /home/adiosa/Wifi_Receiver
source .venv/bin/activate
python csi_viewer.py --port /dev/ttyUSB0 --baud 921600
```

También puedes usar la ruta estable que muestra `/dev/serial/by-id/`.

## Problemas comunes

- **`Permission denied`:** revisa el grupo del dispositivo con `ls -l /dev/ttyUSB0` y los grupos del usuario con `id -nG`. Si el grupo es `dialout`, añade el usuario y vuelve a iniciar sesión:
  ```bash
  sudo usermod -aG dialout "$USER"
  ```
- **Puerto ocupado:** cierra el monitor serie, el monitor ESP-IDF u otro programa que lo esté usando.
- **El puerto abre, pero no hay `CSI_DATA`:** confirma que seleccionaste el puente UART del RX, que el RX está flasheado con la configuración UART y que el TX está encendido y enviando.
- **El TX se ve en el puerto, pero no el CSI:** el visor necesita el puerto del RX; el TX no imprime el flujo `CSI_DATA`.
