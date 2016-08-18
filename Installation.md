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

[Spring Tool Suite](#Spring Tool Suite)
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
  <img src="https://s4.postimg.org/g1exmv1ql/image.png" width="800" />
</p>

Todo lo anterior, para que nos resulte más fácil acceder al programa desde nuestro escritorio, abrimos el archivo STS, lo cual nos desplegará la siguiente interfaz de bienvenida de la aplicación.

<p align="center">
  <img src="https://s4.postimg.org/tp9knpmm5/ccc.png" width="800" />
</p>

# Instalación Maven.

Una vez configurado STS, procedemos a configurar Maven, herramienta utilizada para el control de versiones de las librerías y empaquetamiento de la aplicación. Para la instalación seguiremos los siguientes pasos:

- Descargamos el archivo de instalación de la página oficial, https://archive.apache.org/dist/maven/maven-3/ y  escogemos la version 3.3.3.

<p align="center">
  <img src="https://s3.postimg.org/ghdscvzk3/image.png" width="800" />
</p>

- Descomprimimos el archivo en una carpeta donde se pueda conservar, lo recomendable es guardarla en el sistema de archivos en la ruta **C:\Program Files\Apache Software Foundation\apache-maven-3.3.3**.

- A continuación realizaremos la configuración de las variables de entorno del sistema, para ello damos clic con el botón derecho a **Mi PC -> Propiedades -> Configuraciones avanzadas -> Variables de entorno**

<p align="center">
  <img src="https://s4.postimg.org/sb9se10rh/image.png" width="800" />
</p>

Una vez ubicados en la ventana anterior, procederemos a configurar las variables **M2_HOME** y **M2**, variables de la herramienta **Maven**. 

En windows existen dos tipos de **variables de entorno**: variables de usuario y variables de sistema.

**Variables de sistema**: siempre están establecidas cuando un usuario inicia sesión y no pueden ser cambiadas por cualquier usuario.

**Variables de usuario**: toman precedencia sobre las variables de sistema, el usuario debe agregarlas, modificarlas o eliminarlas. Tienen una excepción a la regla de precedencia con respecto a la variable **PATH**, esta es necesaria para el correcto funcionamiento de la aplicación, y se construye a partir de la concatenación de la **variable del sistema+variable de usuario**. 

Para configuración del proyecto se modifican las variables de usuario. 

Para la configuración realizaremos los siguientes pasos:

1. Corroboramos que la variable JAVA_HOME esté funcionando correctamente, para ello revisamos en las variables de usuario si está creada y con la ruta correcta de JDK. Si esta no estuviera creada, procedemos a configurarla.

<p align="center">
  <img src="https://s4.postimg.org/l2we1e0z1/image.png" width="800" />
</p>

2. Posteriormente, crearemos la variable de usuario **M2_HOME**,  dando clic en **NEW**, dónde nos despliega las opciones para ingresar los datos. En el campo **Variable name**, ingresamos **M2_HOME** y en el campo **Variable value** la ruta de instalación de nuestro **Maven**

<p align="center">
  <img src="https://s4.postimg.org/th4aulyl9/image.png" width="800" />
</p>

3. Para la variable de usuario **M2**, realizamos el procedimiento anterior.
<p align="center">
  <img src="https://s3.postimg.org/tynmxo62r/image.png" width="800" />
</p>

4. Agregamos la variable **PATH**y agregamos la misma variable que M2.
<p align="center">
  <img src="https://s4.postimg.org/umh8qzax9/image.png" width="800" />
</p>

Finalmente comprobamos que tenemos instalado **Maven** en nuestro equipo, para eso abrimos la consola de Windows **cmd** y escribimos el comando **mvn --version**

<p align="center">
  <img src="https://s3.postimg.org/ufgza3brn/image.png" width="800" />
</p>

# Convenciones en STS.

Las convenciones en el desarrollo de la aplicación MARLO, las utilizaremos para manejar una codificación estándar en el contenido de nuestro STS, ésta se regirá bajo unos parámetros que se han establecido inicialmente; dichos parámetros nos indican la manera de indentación del código, el nombre que deben de llevar las variables, la forma de los comentarios, entre otros. A continuación mostraremos el procedimiento para la configuración de dichas convenciones.

## Formatter
### Editor Java.


