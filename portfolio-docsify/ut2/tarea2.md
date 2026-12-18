# Tarea 2. Instalar Windows

El sistema elegido es **Windows 11 Pro 25H2**.

## 2.1. Creación e instalación de SI-UT2-Windows

### Configuración de la máquina virtual

| Opción | Valor |
| --- | --- |
| Disco duro dinámico | 75 GB (VDI) |
| Memoria RAM | 2500 MB |
| Procesadores | 2 |
| Memoria de vídeo | 128 MB |
| Audio | Deshabilitado |
| Red | NAT, con la MAC refrescada a `080027B23E1C` |
| Firmware | EFI, Secure Boot y TPM 2.0, requisitos de Windows 11 |
| ISO | `Win11_25H2_Spanish_x64.iso` |

Para instalar Windows 11 se requieren 4 GB de RAM. Por este motivo, la memoria se amplía a 4096 MB únicamente mientras dura la instalación y, una vez concluida, se restablece en 2500 MB.

![Resumen de la configuración de SI-UT2-Windows en VirtualBox](img/t2-configuracion.png)

![Adaptador de red de SI-UT2-Windows con la dirección MAC refrescada](img/t2-mac.png)

### Proceso de instalación

1. Arrancar con la ISO y pulsar una tecla cuando aparezca «Press any key to boot from CD or DVD».
2. Idioma y teclado: español.
3. Elegir Instalar Windows 11 y, en la clave, No tengo clave de producto.
4. Edición: Windows 11 Pro. Aceptar los términos de licencia.

   ![Selección de la edición Windows 11 Pro](img/t2-edicion.png)

5. Seleccionar el disco sin asignar de 75 GB y pulsar Instalar.

   ![Disco sin asignar de 75 GB en el instalador de Windows](img/t2-disco.png)

   ![Instalación de Windows 11 al 10 %](img/t2-instalando.png)

6. En la configuración inicial, elegir el uso para trabajo o centro educativo y, en las opciones de inicio de sesión, unirse a un dominio. Así se crea un usuario local: `admin` con contraseña `admin`.

![Escritorio de Windows con un documento con mi nombre](img/t2-escritorio.png)

### Comprobación de que todo funciona

- [x] El escritorio carga y se inicia sesión con `admin`
- [x] Hay conexión a Internet: winget descarga programas sin problemas ([Tarea 5](ut2/tarea5.md))
- [x] La tarjeta de red figura como «Este dispositivo funciona correctamente»

En el Administrador de dispositivos queda un solo aviso amarillo, «Dispositivo base del sistema». Es un dispositivo propio de VirtualBox que Windows no reconoce hasta que se instalan las Guest Additions. No afecta al funcionamiento.

## 2.2. Recurso de red (FTP del profesor)

### En el ordenador anfitrión

1. Abrir el Explorador de archivos → Este equipo.
2. Clic derecho en una zona vacía → Agregar una ubicación de red.
3. Elegir una ubicación de red personalizada y escribir la dirección del servidor del profesor: `ftp://10.100.0.1`.
4. Indicar el usuario, o marcar el inicio de sesión anónimo si el servidor lo permite.
5. Ponerle un nombre, en mi caso «ftp-profesor», y finalizar.

### ¿Se puede añadir también desde dentro de la máquina virtual?

Sí. La máquina usa el modo de red NAT, en el que VirtualBox hace de router: las conexiones que salen de la máquina virtual llegan a la red del aula a través del anfitrión. Si el anfitrión alcanza el servidor FTP, la máquina virtual también, y se añade con los mismos pasos.

Lo contrario no funciona: con NAT, otros equipos del aula no pueden iniciar una conexión hacia la máquina virtual. Para eso haría falta el modo Adaptador puente, en el que la máquina recibe su propia IP en la red.

Dejaría de funcionar si el adaptador estuviera desconectado o en modo Red interna o Solo anfitrión, porque no hay salida hacia la red del aula.
