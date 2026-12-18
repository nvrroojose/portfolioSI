# Tarea 3. Controladores

Para resolverlo, hay que eliminar el driver de red defectuoso y sustituirlo por el oficial de MSI. Respetar el orden es clave: hay que descargar primero el nuevo, ya que al retirar el anterior el ordenador puede perder la conexión a Internet.

## Identificación del hardware

La placa base se averigua con Información del sistema (`Win + R` → `msinfo32`), que viene con Windows. Los campos Fabricante de la placa base y Producto de placa base indican el fabricante y el modelo.

![Placa base en Información del sistema](img/t3-msinfo32.png)

También se puede consultar desde PowerShell:

```powershell
Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product, Version
Get-NetAdapter | Select-Object Name, InterfaceDescription, DriverVersion, Status
```

![Placa base consultada con gcim, el alias de Get-CimInstance](img/t3-powershell.png)

El segundo comando muestra la tarjeta de red y la versión de su controlador. Como alternativa gráfica, CPU-Z enseña el modelo en la pestaña Mainboard.

MSI publica las especificaciones de la versión WIFI de esta placa: lleva red por cable Realtek 8126VB de 5 Gbps.

## Desinstalación previa del controlador de red

1. Descargar antes el controlador nuevo (paso 1 del apartado siguiente).
2. Pulsar `Win + X` y abrir Administrador de dispositivos.
3. Desplegar Adaptadores de red.
4. Clic derecho en la tarjeta afectada (la Realtek si se juega por cable, la Wi-Fi si se juega por Wi-Fi) → Desinstalar el dispositivo.
5. Marcar la casilla para intentar quitar el controlador de este dispositivo y pulsar Desinstalar.

![Ventana para desinstalar el dispositivo de red](img/t3-desinstalar.png)

En la captura no aparece la casilla porque la tarjeta virtual usa un controlador incluido en Windows. Sale cuando el controlador lo ha instalado el fabricante. La desinstalación se canceló para no dejar la máquina sin red.

Sin marcar esa casilla, Windows conserva el controlador defectuoso y lo vuelve a instalar al reiniciar.

Como opción más rápida, en Propiedades → Controlador → Revertir al controlador anterior se recupera la versión previa a la actualización. El botón solo está activo si Windows guardó esa versión; en mi máquina virtual sale en gris porque nunca se ha actualizado.

## Actualización paso a paso

1. Entrar en msi.com, buscar PRO B850-S EVO, abrir Soporte → Controladores, elegir la versión de Windows y el tipo LAN Drivers. Descargar Realtek PCI-E Ethernet Drivers si se juega por cable, o el de Wi-Fi que corresponda a la tarjeta.
2. Descomprimir el archivo en el escritorio.
3. Desinstalar el controlador actual como se explica arriba.
4. Ejecutar `setup.exe` como administrador y seguir el asistente.
5. Reiniciar el equipo.
6. Comprobar en Administrador de dispositivos → Propiedades → Controlador que la versión y la fecha son las nuevas.
7. Probar la estabilidad con `ping -n 50 8.8.8.8`: no debe haber paquetes perdidos.

![Descarga del controlador en la web de MSI](img/t3-descarga.png)
En la página de soporte de la placa, el controlador de red por cable para Windows 11 es la versión 10.79.50.1003.

La pestaña donde se comprueba la versión instalada es esta:

![Versión del controlador instalado](img/t3-version.png)

Si Windows Update vuelve a instalar el controlador defectuoso, se puede quitar esa actualización en Configuración → Windows Update → Historial de actualizaciones → Desinstalar actualizaciones.
