# Prueba del protocolo OPC UA con el ESP32

Este proyecto demuestra cómo ejecutar un servidor OPC UA basado en [open62541](https://github.com/open62541/open62541) en un microcontrolador ESP32.

El firmware se probó inicialmente con una placa ESP32 DEV MODULE, aunque también puede utilizarse con otros dispositivos ESP32 compatibles con ESP-IDF y con las interfaces de red admitidas por el proyecto.

El submódulo de open62541 está fijado en el commit `5478e563159ecc3269ccce3d3088135776ca933a` (open62541 v1.1.2).

## Características del firmware

- Inicia un servidor OPC UA **open62541** en el puerto `4840`.
- Se conecta a la red mediante **Wi‑Fi en modo estación** o **Ethernet**.
- Acepta una dirección IPv4 obtenida por DHCP o una dirección IPv4 estática en la configuración de Wi‑Fi.
- Puede obtener una dirección IPv6 de enlace local.
- Sincroniza la hora mediante SNTP usando `pool.ntp.org`.
- Anuncia el servidor mediante mDNS.
- Configura los búferes de envío y recepción OPC UA a 16.000 bytes.
- Ejecuta el servidor dentro de una tarea FreeRTOS dedicada con una pila de 24.336 bytes.
- Supervisa la ejecución con el Task Watchdog de ESP-IDF.
- Registra información de arranque, uso de memoria, dirección IP y estado de la conexión.
- Utiliza el espacio de nombres cero completo; las entradas excluidas se controlan mediante `nodes_blacklist.txt`.
- Habilita suscripciones, eventos y descubrimiento, incluido el descubrimiento multicast.
- Incrementa y conserva un contador de arranque en memoria RTC.

La configuración predeterminada utiliza el nombre de aplicación `open62541 ESP32 Demo`, el identificador de aplicación `open62541.esp32.demo` y el nombre de host mDNS `TinyUA.local`, salvo que se configure otro nombre personalizado.

> [!WARNING]
> El ejemplo está pensado para desarrollo y pruebas locales. El cifrado está desactivado actualmente y no se debe exponer el servidor directamente a una red no confiable sin añadir seguridad OPC UA y protección de red adecuadas.

## Requisitos

- ESP-IDF compatible con ESP32.
- Este proyecto se probó con las ramas `release/v4.1`, `release/v4.2` y `release/v4.3`.
- La configuración original de ESP-IDF usa una versión 4.1 de referencia (commit `5ef1b390026270503634ac3ec9f1ec2e364e23b2`).
- Flash de al menos 4 MB.
- Se recomienda un ESP32 con PSRAM externa. Sin PSRAM, el conjunto de nodos OPC UA puede no caber en la memoria disponible.
- Para Wi‑Fi: un punto de acceso y sus credenciales.
- Para Ethernet: un controlador compatible seleccionado en `menuconfig`.

Las variables de entorno `IDF_PATH` y `PATH` deben apuntar a una instalación válida de ESP-IDF.

## Preparación

Inicializa todos los submódulos antes de compilar:

```bash
cd open62541-esp32
git submodule update --init --recursive
```

Abre el menú de configuración:

```bash
idf.py menuconfig
```

### Red

Dentro de **Ethernet Helper Configuration** selecciona una interfaz y configura sus parámetros:

#### Wi‑Fi

Selecciona **Wi‑Fi** y establece:

- **WiFi SSID**
- **WiFi Password**

Opcionalmente puedes:

- activar **Static IPv4** e introducir dirección IP, máscara, puerta de enlace y DNS;
- desactivar **Obtain IPv6 link-local address** si la red no admite IPv6.

Para DHCP no es necesario configurar una dirección IP fija.

#### Ethernet

Selecciona **Ethernet** y elige uno de los controladores disponibles:

- EMAC interno del ESP32;
- módulo SPI DM9051;
- OpenCores Ethernet MAC para pruebas con QEMU.

Para EMAC interno puedes ajustar el modelo PHY, las líneas SMI MDC/MDIO, el número de PHY y el GPIO de reinicio.

### Nombre del host

Activa **Use custom hostname** y introduce un nombre como `esp-opcua.local`. Recomendamos terminar el nombre en `.local` para que el host pueda resolverse por mDNS.

Si no se configura un nombre personalizado, el firmware requiere una dirección IPv4 estática o utiliza el comportamiento definido por la configuración de red y el nombre predeterminado `TinyUA.local`.

### Memoria y flasheo

Configura en el menú:

- **Serial flasher config** → velocidad y puerto serie adecuados;
- **Flash SPI Mode** → `QIO`;
- **Flash SPI speed** → `40 MHz`;
- **Partition Table** → `Custom partition table`;
- archivo de particiones → `partitions_example.csv`;
- flash total → `4 MB`.

La tabla de particiones personalizada reserva:

| Región | Uso | Tamaño |
|---|---|---:|
| `nvs` | Datos no volátiles | 20 KB |
| `phy_init` | Datos de inicialización PHY | 4 KB |
| `factory` | Aplicación | 2 MB |
| `storage` | Sistema de archivos FAT | 528 KB |

Si tu placa dispone de PSRAM:

1. entra en **Component config**;
2. abre **ESP32-specific**;
3. activa el soporte para RAM externa conectada por SPI;
4. usa los ajustes de PSRAM que correspondan a tu placa.

## Compilación y flasheo

Desde la raíz del proyecto puedes compilar y flashear con:

```bash
idf.py build
idf.py -p <PUERTO> flash
```

Ejemplo en Linux:

```bash
idf.py -p /dev/ttyUSB9 flash
```

Para acelerar la transferencia puedes fijar una velocidad de flasheo más alta:

```bash
export ESPTOOL_BAUD=1500000
idf.py -p /dev/ttyUSB9 flash
```

## Monitorización

Abre el monitor serie con:

```bash
idf.py -p <PUERTO> monitor
```

Ejemplo:

```bash
idf.py -p /dev/ttyUSB9 monitor
```

El monitor muestra:

- modelo y número de núcleos del chip;
- tamaño de flash;
- memoria libre interna, PSRAM y heap global;
- número de arranque;
- estado de la conexión Wi‑Fi o Ethernet;
- sincronización SNTP;
- dirección IPv4 e IPv6;
- estado de inicialización del servidor OPC UA;
- puerto de escucha.

## Conexión al servidor OPC UA

El servidor escucha en `opc.tcp://<DIRECCION-IP-DEL-ESP32>:4840/`.

Por ejemplo:

```text
opc.tcp://192.168.1.42:4840/
```

Si se configuró un nombre personalizado como `esp-opcua.local`, también puede probarse:

```text
opc.tcp://esp-opcua.local:4840/
```

Conecta desde cualquier cliente OPC UA compatible indicando la dirección anterior. Los nombres configurados por el firmware pueden mostrarse como:

- URI de servidor: `open62541.esp32.demo`
- nombre: `open62541 ESP32 Demo`
- capacidades mDNS: `LDS` y `NA`

Al arrancar con una dirección válida, el firmware crea la tarea OPC UA una sola vez. open62541 expone el espacio de nombres cero y sus servicios estándar.

## Integración continua

El flujo de GitHub Actions compila el proyecto con ESP-IDF:

- `v4.1`
- `v4.2`
- `v4.3`

La compilación se realiza para el objetivo `esp32`, descarga los submódulos recursivamente y genera una configuración con el hostname `esp32-host.local`.

## Puerto serie persistente en Linux

Si Linux asigna nombres distintos a la interfaz USB, puedes crear una regla udev para asignar siempre el mismo nombre simbólico.

1. Conecta el ESP32 y localiza su puerto:

```bash
udevadm info -a -n /dev/ttyUSB0 | grep -E '({serial}|{idProduct}|{idVendor})' | head -n3
```

2. Crea una regla:

```bash
sudo nano /etc/udev/rules.d/99-usb-serial.rules
```

3. Sustituye los atributos por los mostrados por `udevadm`:

```text
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="01435008", SYMLINK+="ttyUSB9"
```

4. Desconecta y vuelve a conectar el ESP32. El puerto puede utilizarse después como `/dev/ttyUSB9`.
