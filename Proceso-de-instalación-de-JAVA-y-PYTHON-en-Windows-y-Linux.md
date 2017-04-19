**1.1 PROCESO DE INSTALACIÓN EN WINDOWS (Java)**



Requisitos del sistema Windows ¿Cómo puedo descargar e instalar Java en un equipo con Windows de forma manual?

Verificar el tipo de Sistema que tenga su ordenador.

Nota: la instalación de Java necesita que pueda acceder a Windows como administrador en su computadora.

**Descarga**

Vaya a la página de descarga del manual. "https://www.java.com/es/download/manual.jsp"


* Haga clic en Windows en línea.
* Aparecerá el cuadro de diálogo Descarga de archivos y le pedirá que ejecute o guarde el archivo descargado 
* Para ejecutar el instalador, haga clic en Ejecutar.
* Para guardar el archivo y ejecutarlo más tarde, haga clic en Guardar. 
* Seleccione la ubicación de la carpeta y guarde el archivo en el sistema local. 
* Sugerencia: guarde el archivo en una ubicación conocida de su equipo; por ejemplo, en el escritorio.

![](http://s2.subirimagenes.com/imagen/previo/thump_97215401.png)

**Instalación**

Se recomienda, antes de proceder con la instalación en línea, desactivar el cortafuegos de Internet. En algunos casos, la configuración del cortafuegos predeterminado se establece para rechazar todas las instalaciones automáticas o en línea, como la instalación en línea de Java. Si el cortafuegos no se configura correctamente, podría impedir la operación de descarga/instalación de Java en determinadas circunstancias. Consulte las instrucciones del manual específico del cortafuegos de Internet para desactivarlo.

Haga doble clic en el archivo guardado para iniciar el proceso de instalación.

Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación. 

![](https://www.java.com/ga/images/es/java_welcome.jpg)

**1.2 PROCESO DE INSTALACIÓN EN WINDOWS (Python)**

Descargamos desde python.org/releases la versión ‘Windows X86-64 MSI Installer’ (Última versión estable de Python para Windows hasta la fecha). Una vez descargado, hacemos doble-click en el instalador y aceptamos todas la condiciones del instalador, no hay que preocuparnos por configuraciones avanzadas, el instalador es sencillo de usar. Una vez finalizada la instalación, ya deberíamos tener Python corriendo en nuestro sistema.

**Configuración de Python**

1. Ve a Equipo y, debajo de la barra de menús, haz click en Propiedades de sistema.
1. Ahora ve a Configuración avanzada del sistema, a la izquierda.
1. Te saldrá una ventana como la de la siguiente imagen. Ve al botón Variables de entorno... y haz click sobre él.
1. En la siguiente ventana que te aparece, busca en la parte de abajo Path. Selecciona la línea y luego haz click en "Editar" (o haz doble click en la fila de Path).
1. En la siguiente ventana, lo que tenemos que hacer es escribir un par de cosas en el cuadro de abajo, el que dice Valor de la variable. En este cuadro aparecen las rutas de todos los programas que tenemos instalados. Por eso, no tiene por qué aparecer lo mismo en la imagen de abajo que en tu ordenador. Eso solo significa que probablemente el último programa que yo instalé fue Calibre ;)
1. Tienes que ir al final del texto de ese cuadro y pegar ";" seguido de la ruta de la carpeta en que hayas instalado Python. Esto es importante: puede que también sea "D:\Programas\Python\", pero no tiene por qué.
1. Tienes que averiguar dónde instalaste Python. Para ello, cuando estés en la carpeta correcta, puedes copiar la ruta con el siguiente truco: haz click en la barra superior (donde puedes navegar hacia carpetas anteriores) sobre la parte vacía. Así seleccionarás la ruta de esa carpeta.
1. Ahora solo tienes que copiar y pegar ese texto al final del cuadro Valor de la variable, que vimos antes (recuerda, seguido de un punto y coma -;-).
1. Y el último paso es que vuelvas a pegar, detrás de otro punto y coma, esa misma ruta que tienes copiada en el portapapeles más el texto "\Scripts", como se ve en la imagen.

**2.1 PROCESO DE INSTALACIÓN EN LINUX (Java)**



Requisitos del sistema Linux Consulte las configuraciones del sistema compatibles para obtener información sobre plataformas, sistemas operativos, administradores de escritorio y exploradores compatibles.

Nota: Para descargar otros tipos de Java de Linux, consulte Java para Ubuntu, Java para Fedora

**Descarga**

Este procedimiento instala Java Runtime Environment (JRE) para plataformas Linux basadas en RPM, como Red Hat y SuSE, mediante un archivo binario RPM (.rpm) en la ubicación del sistema. Debe ser un usuario raíz para realizar esta instalación.

1. Vaya a "http://java.com" y haga clic en el botón Descargar.
1. Debe aceptar el acuerdo de licencia para poder descargar el archivo.
1. Descargue y compruebe el tamaño del archivo de descarga para asegurarse de que ha descargado el paquete de software completo y que éste no está dañado. Antes de descargar el archivo, consulte su tamaño en bytes indicado en la página de descarga del sitio web. Una vez terminada la descarga, compare ese tamaño con el del archivo descargado para asegurarse de que son iguales.

**Instalación**

Java para plataformas Linux
1. Cambie al directorio en el que desee efectuar la instalación. Escriba: cd nombre_ruta_acceso_directorio Por ejemplo, para instalar el software en el directorio /usr/java, escriba: cd /usr/java/

1. Mueva el archivo binario de almacenamiento .tar.gz al directorio actual.
1. Desempaquete el tarball e instale Java tar zxvf jre-8u73-linux-i586.tar.gz

1. Los archivos Java se instalan en un directorio denominado jre1.8.0_73 en el directorio actual.  En este ejemplo, se ha instalado en el directorio /usr/java/jre1.8.0_73.

1. Suprima el archivo .tar.gz si desea ahorrar espacio en el disco.

**2.2 PROCESO DE INSTALACIÓN EN LINUX (Python)**


**Descarga**

Vamos a la pagina web oficial de Python (https://www.python.org/downloads/) y descargamos un archivo con la extensión .tar.xz

El archivo que descargue es Python-3.5.1.tar.xz , creamos una carpeta llamada python35 y ponemos el archivo .tar.xz alli y luego lo descomprimimos

**Instalación**

1. Después de descomprimido vamos abrir la terminal e ingreasamos como superusuarios(root) que es escribiendo su y luego nos pide la contraseña

1. Nos desplazamos en donde esta la carpeta descomprimida que esta en python35/Python-3.5.1

1. Recuerden antes de hacer estos pasos tienes que tener todos los permisos,por eso al principio entramos como superusuarios para no tener problemas.

1. luego escribimos: "./configure"

1. después que se termine el proceso escribimos: make

1. después escribimos: make install

1. después de hacer todo esto vamos a ver si funciona escribimos ahi mismo  /usr/local/bin/python3.5

**Configuración**

1. Para convertirse en usuario raíz, ejecute el comando su e introduzca la contraseña del superusuario.

1. Cambie al directorio en el que desee efectuar la instalación. Escriba: cd nombre_acceso_ruta_directorio Por ejemplo, para instalar el software en el directorio /usr/java/ , escriba: cd /usr/java

1. Desinstale todas las instalaciones anteriores de los paquetes Java. rpm -e nombre_paquete

1. Instale el paquete. rpm -ivh jre-8u73-linux-x64.rpm 

1. Para actualizar un paquete: rpm -Uvh jre-8u73-linux-x64.rpm 

1. Suprima el archivo .rpm si desea ahorrar espacio en el disco. 

1. Salga del shell de raíz. No es necesario reiniciar.

