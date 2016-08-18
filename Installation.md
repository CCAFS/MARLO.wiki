# MARLO MANUAL DE CONFIGURACIÓN PARA LAS HERRAMIENTAS DE DESARROLLO

***

> ## Tabla de contenido
1. **Spring Tool Suite**
2. **Instalación Maven**
3. **Convenciones en STS**
 1. **Formatter**
 2. **Imports**
 3. **Save Actions**
 4. **Configuración de Code Template**
 5. **Otras configuraciones**
4. **Configuración de MySQL**
5. **Configuración de GitHub en STS**
6. **Configuración de Maven en STS**
7. **Configuración del certificado SSL**
8. **Configuración del archivo de propiedades**
> 9. **Configuración de arranque**

***

En el siguiente manual encontraremos el uso de las herramientas básicas utilizadas hasta ahora para el desarrollo de la aplicación MARLO. Las herramientas que configuraremos  son:

- Spring Tool Suite.
- Maven.
- Freemarker.

# Spring Tool Suite
Spring Tool Suite (**STS**), es un framework de desarrollo de aplicaciones en Eclipse, este provee un ambiente de trabajo basado en el modelo vista-controlador; dicho framework será usado en el desarrollo de la aplicación  MARLO.

Para la instalación de Spring, debemos comprobar inicialmente si tenemos instalada una versión reciente de Java SE Development Kit (**JDK**);  se recomienda 7u o superior; si no se tiene, se deberá descargar la versión más reciente en la página oficial y posteriormente instalarlo siguiendo las instrucciones descritas en el siguiente sitio web.

http://www.oracle.com/technetwork/es/java/javase/downloads/index.html

Una vez instalado el JDK, se procede a la descarga de la herramienta STS, ingresando a la página web oficial https://spring.io/tools/sts descargaremos el paquete de instalación en una versión actual, dependiendo la arquitectura de nuestra máquina elejimos la arquitectura (32 o 64 bits).


<p align="center">
  <img src="https://s4.postimg.org/paxibuen1/image.png" width="800" />
</p>

Una vez descargado el archivo de instalación, procedemos a descomprimir el archivo .zip, con las herramientas que dispongamos para ello (Winzip, 7-zip entre otros). Después de descomprimido, lo guardamos en un lugar seguro ya que este contendrá los archivos necesarios para la ejecución de la plataforma. 

Por recomendación y facilidad de ubicación del archivo creamos un acceso directo al escritorio del aplicativo, para ello buscamos la ruta
\spring-tool-suite-3.8.1.RELEASE-e4.6-win32-x86_64\sts-bundle\sts-3.8.1.RELEASE 
y creamos un acceso directo al escritorio del archivo STS.exe.
<p align="center">
  <img src="https://s4.postimg.org/g1exmv1ql/image.png" width="400" />
</p>

