# Tarea 4. Línea de comandos GNU/Linux: instalación de apps

En Lubuntu se puede instalar software de tres formas: desde la tienda gráfica (Discover), con `apt` y con Flatpak.

## Actualizar el sistema

```bash
sudo apt update
sudo apt upgrade -y
```

`apt update` refresca la lista de paquetes y `apt upgrade` instala las versiones nuevas.

`apt update` encontró 643 paquetes por actualizar:

![Resultado de apt update en Lubuntu](img/t4-actualizar.png)

## FileZilla desde la tienda de aplicaciones

La tienda de Lubuntu es **Discover**. La instalación mínima incluye solo el escritorio, así que si no aparece en el menú se instala con:

```bash
sudo apt install -y plasma-discover
```

Después se abre **Discover**, se busca *FileZilla* y se pulsa **Instalar**. Al terminar, el botón cambia a **Eliminar**:

![FileZilla en Discover](img/t4-filezilla.png)

## Kazam y Visual Studio Code con apt

Kazam está en los repositorios de Ubuntu 24.04

```bash
sudo apt install -y kazam
```

![Kazam instalado](img/t4-kazam.png)

Visual Studio Code no está en esos repositorios, de modo que se descarga el paquete `.deb` oficial de Microsoft y se instala con `apt`:

```bash
wget -O code.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"
sudo apt install -y ./code.deb
code --version
```

El `./` indica a `apt` que es un archivo local y no un paquete del repositorio.

![Visual Studio Code instalado](img/t4-vscode.png)

| Distribución | Comando equivalente |
| --- | --- |
| Debian, Ubuntu, Lubuntu | `sudo apt install <paquete>` |
| Arch, EndeavourOS | `sudo pacman -S <paquete>` |
| Fedora, Red Hat | `sudo dnf install <paquete>` |

## OBS y Spotify con Flatpak

Primero se instala Flatpak y se añade el repositorio Flathub:

```bash
sudo apt install -y flatpak
sudo flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Para OBS se entra en su página de Flathub, se descarga el archivo `.flatpakref` y se instala. Como la instalación mínima no trae navegador, aquí se descarga con `wget`:

```bash
wget https://dl.flathub.org/repo/appstream/com.obsproject.Studio.flatpakref
flatpak install ./com.obsproject.Studio.flatpakref
flatpak run com.obsproject.Studio
```

![OBS instalado con Flatpak](img/t4-obs.png)

Spotify se instala directamente por su identificador:

```bash
flatpak install flathub com.spotify.Client
flatpak run com.spotify.Client
flatpak list
```

![Spotify instalado con Flatpak](img/t4-spotify.png)

`flatpak list` confirma que las dos aplicaciones están instaladas:

![Lista de aplicaciones de Flatpak](img/t4-flatpak-list.png)

El paquete de Spotify lo mantiene la comunidad: Flathub avisa de que Spotify no lo verifica ni le da soporte.

## Si Flatpak falla

OBS también está en los repositorios, así que se puede usar el instalador nativo:

```bash
sudo apt install -y obs-studio
```

Flatpak descarga, además del programa, las bibliotecas que necesita (los runtimes), por lo que ocupa más. A cambio, funciona igual en cualquier distribución y aísla la aplicación del sistema.
