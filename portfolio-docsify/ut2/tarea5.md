# Tarea 5. Línea de comandos Windows: winget

`winget` es el gestor de paquetes de Windows: busca, instala, actualiza y quita programas desde la terminal. Cada programa se identifica con un ID único, que evita instalar otro de nombre parecido.

Todos los comandos se han ejecutado en `SI-UT2-Windows`, en una terminal abierta como administrador.

![Error de certificado del origen msstore](img/t5-00-msstore.png)

## Nivel básico

### 1. Buscar aplicaciones

```powershell
winget search vlc
winget search 7zip
winget search notepad++
```

| Aplicación | ID |
| --- | --- |
| VLC | `VideoLAN.VLC` |
| 7-Zip | `7zip.7zip` |
| Notepad++ | `Notepad++.Notepad++` |

![Búsqueda con winget](img/t5-01-search.png)

### 2. Instalar 7-Zip por su ID

```powershell
winget install 7zip.7zip
```

Con el ID completo no hay confusión posible. Si hubiera varias coincidencias, se puede añadir `--id 7zip.7zip -e`, donde `-e` (*exact*) obliga a que el ID sea idéntico.

![7-Zip instalado](img/t5-02-install.png)

### 3. Mostrar información de VLC

```powershell
winget show videolan.vlc
```

Muestra versión, editor, licencia, página web, URL del instalador y su hash SHA256.

![Información del paquete VLC](img/t5-03-show.png)

## Nivel intermedio

### 4. Actualizar aplicaciones

```powershell
winget upgrade
winget upgrade notepad++.notepad++
winget list notepad++
```

La primera orden se limita a mostrar lo que cuenta con una actualización; la segunda pone al día exclusivamente Notepad++. Para verificarlo, instalé previamente una edición más antigua, la 8.8.9. Al completar el proceso, pasó a la 8.9.9.1, tal como refleja `winget list`. App Installer y Terminal Windows también disponían de versiones más recientes y quedaron sin modificar.


![Actualizaciones disponibles](img/t5-04-upgrade.png)

### 5. Desinstalar 7-Zip

```powershell
winget uninstall 7zip.7zip
```

![7-Zip desinstalado](img/t5-05-uninstall.png)

### 6. Exportar los programas instalados

```powershell
winget export -o apps.json
type apps.json
```

El JSON solo incluye programas que existen en algún origen de winget. Para los demás muestra el aviso Installed package is not available from any source y no los exporta. La captura muestra el final de los avisos y el final del archivo.

![Archivo apps.json](img/t5-06-export.png)

### 7. Importar la lista en otra máquina

```powershell
winget import apps.json --no-upgrade
```

Hay que copiar antes `apps.json` a la otra máquina (carpeta compartida o USB) y ejecutar el comando en la carpeta donde esté. `--no-upgrade` evita actualizar lo que ya esté instalado.

La captura es de la misma máquina, no de una segunda: como los programas ya estaban, winget lee la lista y responde «Package is already installed». En un equipo nuevo los descargaría e instalaría.

![Importación de apps.json](img/t5-07-import.png)

## Nivel avanzado

### 8. Instalar una versión concreta de Node.js

```powershell
winget show openjs.nodejs.lts --versions
winget install openjs.nodejs.lts -v 26.14.0
node -v
```

La primera instrucción muestra qué versiones están disponibles. Escogí la 26.14.0, en lugar de la más reciente (26.15.0), para verificar que `-v` (`--version`) se ajusta a la solicitada. Al ejecutar `node -v` en una nueva pestaña para que recoja el `PATH` actualizado, el resultado es `v26.14.0`.

![Versión elegida de Node.js](img/t5-08-node.png)

### 9. Instalar Google Chrome sin interacción

```powershell
winget install google.chrome --silent --accept-package-agreements --accept-source-agreements
```

| Parámetro | Para qué sirve |
| --- | --- |
| `--silent` | Instala sin mostrar ventanas |
| `--accept-package-agreements` | Acepta la licencia del programa |
| `--accept-source-agreements` | Acepta las condiciones del origen |

![Google Chrome instalado](img/t5-09-chrome.png)

### 10. Gestión de orígenes

```powershell
winget source list
winget source remove msstore
winget source list
winget source reset --force
winget source list
```

winget carece de un subcomando para habilitar o deshabilitar orígenes: `msstore` se desactiva eliminándolo y se reactiva mediante `reset --force`, que restablece todos los orígenes por defecto. Usar `winget source reset msstore --force` no sirve, puesto que winget ya no localiza un origen bajo esa denominación. Las dos órdenes requieren una terminal ejecutada como administrador (documentación de Microsoft).

![Orígenes de winget](img/t5-10-source.png)
