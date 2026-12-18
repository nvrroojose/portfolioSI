# Tarea 1. Instalar GNU/Linux y actualizar

El sistema elegido es **Lubuntu 24.04 LTS**, una distribución basada en Debian (a través de Ubuntu), con escritorio LXQt.

## 1.1. Creación e instalación de SI-UT2-Linux

### Configuración de la máquina virtual

| Opción | Valor |
| --- | --- |
| Disco duro dinámico | 45 GB (VDI, sin marcar «Reservar completamente») |
| Memoria RAM | 2500 MB |
| Procesadores | 2 |
| Memoria de vídeo | 128 MB |
| Audio | Deshabilitado |
| Red | NAT, con la MAC refrescada a `080027FF1C9D` |
| ISO | `lubuntu-24.04-desktop-amd64.iso` |

Para actualizar la dirección MAC, pulsa el botón azul situado a su lado en Configuración → Red. De este modo evitas que coincida con la de otra máquina virtual en la misma red.


![Resumen de la configuración de SI-UT2-Linux en VirtualBox](img/t1-configuracion.png)

![Adaptador de red de SI-UT2-Linux con la dirección MAC refrescada](img/t1-mac.png)

### Proceso de instalación

1. Arrancar la máquina con la ISO, elegir **español de España** y pulsar **Install Lubuntu**.
2. Ubicación: Europe / Madrid. Teclado: español.
3. Tipo de instalación: **Minimal Installation**, solo el escritorio. No se actualiza durante la instalación.

   ![Instalador de Lubuntu con la opción Minimal Installation marcada](img/t1-minima.png)

4. Particiones: **Borrar el disco**. Solo afecta al disco virtual de 45 GB, no al del ordenador.

   ![Instalador de Lubuntu con Borrar el disco seleccionado](img/t1-particiones.png)

5. Usuario y contraseña: `admin`.
6. Revisar el resumen y pulsar **Instalar**.

   ![Resumen de la instalación de Lubuntu](img/t1-resumen.png)

   ![Instalación de Lubuntu al 90 %](img/t1-instalando.png)

   ![Pantalla final del instalador de Lubuntu](img/t1-terminado.png)

Al reiniciar, la máquina arranca desde su disco y pide la contraseña de `admin`:

![Pantalla de inicio de sesión de Lubuntu con el usuario admin](img/t1-login.png)

![Escritorio de Lubuntu con un documento con mi nombre](img/t1-escritorio.png)

## 1.2. Actualización en Lubuntu

Primero se actualizan las aplicaciones y después se pasa a la última versión del sistema:

```bash
sudo apt update
sudo apt upgrade -y
sudo do-release-upgrade
```

| Comando | Qué hace |
| --- | --- |
| `apt update` | Descarga la lista de versiones disponibles, sin instalar nada |
| `apt upgrade` | Actualiza los programas instalados |
| `do-release-upgrade` | Pasa a la siguiente versión de la distribución |

![Actualización de Lubuntu en curso](img/t1-actualizacion.png)

`do-release-upgrade` exige tener antes todo al día. En esta máquina avisa de que aún quedan actualizaciones, porque Ubuntu reparte algunas por fases; se instalan con `sudo apt full-upgrade` o esperando a que le lleguen al equipo:

![Aviso de do-release-upgrade](img/t1-release-upgrade.png)

El proceso se detiene con `Ctrl + C` después de hacer la captura. Conviene cortarlo mientras descarga paquetes: si se interrumpe mientras los instala, se repara con `sudo dpkg --configure -a`.

## 1.3. Caso práctico: EndeavourOS

EndeavourOS se actualiza en modo texto con un solo comando:

```bash
sudo pacman -Syu
```

| Opción | Significado |
| --- | --- |
| `-S` | Sincroniza: instala paquetes desde los repositorios |
| `y` | Refresca la lista de paquetes |
| `u` | Actualiza todos los que tengan versión nueva |

EndeavourOS toma como base Arch Linux y sigue un modelo rolling release: no existen lanzamientos fijos como la 24.04, y con esta orden se ponen al día simultáneamente tanto las aplicaciones como el sistema. Para abarcar también los paquetes comunitarios de AUR, se emplea yay sin sudo:

```bash
yay -Syu
```

Si la actualización falla por las claves de firma, los desarrolladores recomiendan actualizar antes el paquete `endeavouros-keyring` o usar su herramienta `eos-update`.
