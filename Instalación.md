# MARLO MANUAL DE CONFIGURACIÓN PARA LAS HERRAMIENTAS DE DESARROLLO

***

> ## Tabla de contenido
1. **[Spring Tool Suite](#spring-tool-suite)**
2. **[Instalación Maven](#instalación-maven)**
3. **[Convenciones en STS](#convenciones-en-sts)**
 1. **[Formatter](#formatter)**
 2. **[Imports](#imports)**
 3. **[Save Actions](#save-actions)**
 4. **[Configuración de Code Template](#configuración-de-code-template)**
 5. **[Otras configuraciones](#otras-configuraciones)**
4. **[Configuración de MySQL](#configuración-de-mysql)**
5. **[Configuración de GitHub en STS](#configuración-de-github-en-sts)**
6. **[Configuración de Maven en STS](#configuración-de-maven-en-sts)**
7. **[Configuración del certificado SSL](#configuración-del-certificado-ssl)**
8. **[Configuración del archivo de propiedades](#configuración-del-archivo-de-propiedades)**
9. **[Configuración de tomcat para Pentaho](#configuración-de-tomcat-para-pentaho)**
> 10. **[Configuración de arranque](#configuración-de-arranque)**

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

1. Corroboramos que la variable **JAVA_HOME** esté funcionando correctamente, para ello revisamos en las variables de usuario si está creada y con la ruta correcta de **JDK**. Si esta no estuviera creada, procedemos a configurarla.
<p align="center">
  <img src="https://s4.postimg.org/l2we1e0z1/image.png" width="400" />
</p>

2. Posteriormente, crearemos la variable de usuario **M2_HOME**,  dando clic en **NEW**, dónde nos despliega las opciones para ingresar los datos. En el campo **Variable name**, ingresamos **M2_HOME** y en el campo **Variable value** la ruta de instalación de nuestro **Maven**
<p align="center">
  <img src="https://s4.postimg.org/th4aulyl9/image.png" width="400" />
</p>

3. Para la variable de usuario **M2**, realizamos el procedimiento anterior.
<p align="center">
  <img src="https://s3.postimg.org/tynmxo62r/image.png" width="400" />
</p>

4. Agregamos la variable **PATH** y agregamos la misma variable que **M2**.
<p align="center">
  <img src="https://s4.postimg.org/umh8qzax9/image.png" width="400" />
</p>

Finalmente comprobamos que tenemos instalado **Maven** en nuestro equipo, para eso abrimos la consola de Windows **cmd** y escribimos el comando **mvn --version**

<p align="center">
  <img src="https://s3.postimg.org/ufgza3brn/image.png" width="400" />
</p>

# Convenciones en STS.

Las convenciones en el desarrollo de la aplicación MARLO, las utilizaremos para manejar una codificación estándar en el contenido de nuestro STS, ésta se regirá bajo unos parámetros que se han establecido inicialmente; dichos parámetros nos indican la manera de indentación del código, el nombre que deben de llevar las variables, la forma de los comentarios, entre otros. A continuación mostraremos el procedimiento para la configuración de dichas convenciones.

## Formatter

### Editor Java.

El proceso consta de importar ciertos estilos establecidos en el código de la aplicación, para la importación de dichos estilos haremos el siguiente proceso:

Iremos a **Window-Preferences->Java>Code Style->Formatter**

<p align="center">
  <img src="https://s3.postimg.org/c31lecgs3/image.png" width="800" />
</p>

Luego importamos el archivo que contiene el estilo de código a utilizar, dando clic en **import** e importando el archivo el archivo **ccafs-java-style-config.xml**.

<p align="center">
  <img src="https://s4.postimg.org/4i9w6kd4t/image.png" width="800" />
</p>

Luego nos aparecerá la convención de Java que hemos importado, damos clic en aceptar.



Para JavaScript realizamos el proceso anterior, pero cambiando la ruta de configuración. **Window-Preferences->JavaScript>Code Style->Formatter** e importando el archivo el archivo **ccafs-javascript-style.xml**.

### Editor Web.
Para esto ingresamos a la ruta **Window-Preferences->Web>CSS Files**, en ella editamos las siguientes opciones:

En este modificaremos la opción **Encoding** a ISO 10646/Unicode(UTF-8)

<p align="center">
  <img src="https://s3.postimg.org/8tnachszn/image.png" width="800" />
</p>

### Editor Web CSS.

Para esto ingresamos a la ruta **Window-Preferences->Web->CSS->Editor**, en ella editamos las siguientes opciones:

- En el bloque **Formating**, en la opción **Line width** digitamos 120; posteriormente seleccionamos los tres checkbox (**Insert line, Insert whitespace y disable**), luego seleccionamos la opción **Indent using spaces** y finalmente en **Indentation size** escogemos 2.

- En el bloque **Capitalization style**, seleccionamos las siguientes opciones. 

Bloque **Identifier**-> Opción **Uppercase**
Bloque  **Type selections**-> Opción **Lowercase**
Bloque **Property name**-> Opcion  **Lowercase**
Bloque  **Property value**-> Opción **Lowercase**

<p align="center">
  <img src="https://s4.postimg.org/ex04e5dst/image.png" width="800" />
</p>


## Imports

El proceso consta de organizar el orden que tendrán las clases que importemos en nuestro código Java. Para realizarlo seguiremos los siguientes pasos:

Iremos a **Window->Preferences->Java>Code Style->Organize Imports**

Damos en clic en el botón **Import**, luego importamos el archivo adjunto **ccafs-java-style.importorder**.

Posteriormente revisamos las opciones configuradas.

<p align="center">
  <img src="https://s3.postimg.org/u42q6q32b/image.png" width="800" />
</p>

## Save Actions

Este proceso nos ayudará a que nuestro código tenga las correcciones automáticas una vez lo guardemos.Iremos a la ruta **Window-Preferences->Java->Editor->SaveActions**, habilitamos **Format source code -> Fomrat all lines**. Luego se habilita **Additional actions**, posteriormente al botón configurar, modificaremos la ruta de cada una de las opciones. Una vez en la ventana emergente **Additional Save Actions**, modificaremos las opciones de cada una de las pestaña de la ventana.

### Save Actions Java

#### Code Organizing

- Seleccionar el checkbox **Correct indentación**.
- Seleccionar el checkbox **Sort members**.
- Clic botón **OK**.

<p align="center">
  <img src="https://s4.postimg.org/hw29oyqwt/image.png" width="800" />
</p>

#### Code Style

- En el bloque **Control statements** seleccionamos el checkbox ”**Use blocks in if/while/for/do statements**“- Opción **Always**.

- En el bloque **expressions** deshabilitamos el check ‘**Use parentheses in expressions**’ y el check ‘**Convert for loops to enhanced**’.

-En los bloques ’**Variable declarations**’ y ‘**Functional interfaces**’ dejamos las opciones que trae por defecto.

<p align="center">
  <img src="https://s3.postimg.org/khbvdyx1f/image.png" width="800" />
</p>

#### Member Accesses

-En el bloque ‘**Non static accesses**’, seleccionamos la opción ‘**Use this qualifier for method accceses**’ opción ‘**Always**’.
<p align="center">
  <img src="https://s4.postimg.org/5pxgspm8d/image.png" width="800" />
</p>

#### Missing Code
Seleccionamos la opción ‘**Add missing Annotations**’.

<p align="center">
  <img src="https://s3.postimg.org/l2etxo4xf/image.png" width="800" />
</p>

#### Unnecessary Code
En esta parte dejamos las opciones por defectos , revisar que correspondan con la imagen de de abajo.
<p align="center">
  <img src="https://s3.postimg.org/m8gmcqoc3/image.png" width="800" />
</p>

Revisamos que nuestra convención esté correctamente, para eso revisamos las opciones generales de **Save Actions**.
<p align="center">
  <img src="https://s4.postimg.org/5vcf91wcd/image.png" width="800" />
</p>

### Save Actions - Javascript
Ingresamos a la ruta **Window-Preferences->JavaScript->Editor->SaveActions** Seleccionamos el botón **Configure**, y en la ventana emergente editamos las siguientes opciones:

#### Code Style
Seleccionamos el check **Use blocks if/while/for/do statements**, opción **Always**.
<p align="center">
  <img src="https://s4.postimg.org/yt0qim5wt/image.png" width="800" />
</p>

#### Unnecessary Code
Seleccionamos todos los checkbox de esta sección exceptuando **Vars**.  
<p align="center">
  <img src="https://s4.postimg.org/4frebnv5p/image.png" width="800" />
</p>

#### Code Organizing 
Seleccionamos el check **Remove trailing whitespace** opción **All lines**.
<p align="center">
  <img src="https://s4.postimg.org/u0rus0eh9/image.png" width="800" />
</p>

En esta parte comprobamos si las opciones fueron configuradas correctamente.
<p align="center">
  <img src="https://s3.postimg.org/c8zgep4s3/image.png" width="800" />
</p>

## Configuración de Code Template

Luego configuramos los archivos por defecto de Java, para eso:

Ingresamos a la ruta **Window-Preferences->Java>Code Style->Code Template** y en la ventana vamos a la ruta **Code->New Java Files**, luego damos clic en el botón **Edit**.
<p align="center">
  <img src="https://s4.postimg.org/9jo1bvnql/image.png" width="800" />
</p>

Ingresamos la siguiente estructura de cabecera para nuestras clases en Java y damos clic en aceptar.
<p align="center">
  <img src="https://s4.postimg.org/54toh9kv1/image.png" width="800" />
</p>

License Text:
```
/*****************************************************************
 * This file is part of Managing Agricultural Research for Learning & 
 * Outcomes Platform (MARLO).
 * MARLO is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * at your option) any later version.
 * MARLO is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
 * GNU General Public License for more details.
 * You should have received a copy of the GNU General Public License
 * along with MARLO. If not, see <http://www.gnu.org/licenses/>.
 *****************************************************************/
```

## Otras configuraciones.
- Iremos a la ruta **Window-Preferences->General>Editors->Text Editors**, donde modificaremos las opciones de **Displayed tab width** en 2,  y la opción **Print margin column** en 120.
<p align="center">
  <img src="https://s4.postimg.org/y067im7jh/image.png" width="800" />
</p>

- Otra configuración a realizar es los Workspace, para eso vamos a la ruta **Window-Preferences->General>Workspace**, donde configuramos en Other la opción UTF-8.
<p align="center">
  <img src="https://s4.postimg.org/ghum4npxp/image.png" width="800" />
</p>

# Configuración de MySQL 
Debemos tener instalado el motor base de datos de MySQL, después de escoger nuestra herramienta de acceso a los datos, en este caso MySQL Workbech, crearemos la base de datos **ccafs_marlo**; posteriormente importamos el archivo script sql adjunto **marlo db 08-04-2016.sql**. 

Con esto preparamos la base de datos para la operación del sistema.
<p align="center">
  <img src="https://s3.postimg.org/z9juego8z/image.png" width="800" />
</p>

# Configuración de GitHub en STS.
Para configurar el GitHub, primero debemos de tener instalado la herramienta en nuestro pc, esto lo podemos hacer desde la página oficial https://windows.github.com/.

Después desde el **STS**, le damos clic en **File->Import->Git->Project From Git**.
<p align="center">
  <img src="https://s3.postimg.org/pvuq5e3nn/image.png" width="400" />
</p>

Luego seleccionamos **Clone URI** 
<p align="center">
  <img src="https://s4.postimg.org/geszz3yyl/image.png" width="400" />
</p>

En el campo **URI** ingresamos la ruta del proyecto en github https://github.com/CCAFS/MARLO.git
<p align="center">
  <img src="https://s4.postimg.org/ukg9mmpul/image.png" width="400" />
</p>

Luego agregamos todos los Branch y damos clic en **Next**.
<p align="center">
  <img src="https://s4.postimg.org/denc7paz1/image.png" width="400" />
</p>

Posteriormente configuramos el **Wokspace** (Ruta donde tengamos instalado nuestro proyecto).
<p align="center">
  <img src="https://s4.postimg.org/lwblrqqh9/image.png" width="400" />
</p>

Luego seleccionamos **Import as general project** y **Working Directory**.
<p align="center">
  <img src="https://s3.postimg.org/nfn2w9ps3/image.png" width="400" />
</p>

Finalmente el nombre del Proyecto y damos clic en **Finish**.
<p align="center">
  <img src="https://s4.postimg.org/nhubw6hy5/image.png" width="400" />
</p>

# Configuración de Maven en STS.

Elimine el proyecto de Eclipse, pero no del disco.

<p align="center">
  <img src="https://s28.postimg.org/7xadtxg0t/image.png" width="400" />
</p>

Para empezar vamos a la ruta **File->Import -> Maven -> Existing Maven Projects**.
<p align="center">
  <img src="https://s4.postimg.org/q0jgsfq5p/image.png" width="400" />
</p>

Luego le damos clic en **browse** (Root Directory), buscamos nuestro **Workspace**, le agregamos todas las dependencias y damos clic en **Finish**.

<p align="center">
  <img src="https://s4.postimg.org/r04mfyx5p/image.png" width="400" />
</p>

Vamos a la ruta **Run -> Run Configurations -> Maven Build** y le damos doble clic. En **Maven Runtime** Damos clic en **Configure**
<p align="center">
  <img src="https://s3.postimg.org/7pi0l1j4z/image.png" width="400" />
</p>

Damos clic en **Add** y agregamos la ruta de la carpeta de instalación de **Maven**, le agregamos un nombre y le damos clic en **Finish**.
<p align="center">
  <img src="https://s3.postimg.org/x39qn2rhf/image.png" width="400" />
</p>

Finalmente nos ubicamos en el workspace en una consola de Windows, y ejecutamos la siguiente instrucción **mvn clean install**.
<p align="center">
  <img src="https://s4.postimg.org/kk9sf55t9/image.png" width="400" />
</p>

# Configuración del certificado SSL.
A la aplicación se le debe de configurar el certificado, para eso copiaremos en la carpeta **…\Workspace\MARLO\marlo-web** el archivo adjunto **.keystore**.
<p align="center">
  <img src="https://s3.postimg.org/wxl5jkftv/image.png" width="400" />
</p>

# Configuración del archivo de propiedades.
Nos ubicamos en el **package explorer** de STS, y ubicamos la ruta **\MARLO\configuration\dev**, creamos una copia del archivo marlo.properties.sample, y a este nuevo le cambiamos la extensión a marlo.properties, después de esto procedemos configurarlo con los datos de acceso a la base de datos.

Existen tres directorios con properties independientes creados por maven para cada ambiente: 

- dev (Development)
- pro (Production)
- test (Testing)
<p align="center">
  <img src="https://s4.postimg.org/64vd5pw7h/image.png" width="400" />
</p>

# Configuración de tomcat para Pentaho.

Hacer una copia del archivo context.xml.sample ubicado en el directorio /marlo-web/tomcat/
y nombrarlo a “context.xml”

Configuramos dicho archivo con los parámetros descritos en la siguiente imagen:
- **userdatabase**: Nombre de usuario de Mysql.
- **databasePass**: contraseña de Mysql.
- **url**: Nombre de host, puerto y nombre de la base de datos.

<p align="center">
  <img src="https://s27.postimg.org/5kn1ccjzn/image.png" width="400" />
</p>

# Configuración de arranque.

Nos ubicamos en la ruta **Run->Run configurations**, en la parte izquierda buscamos el **Maven Build**, damos clic derecho y editamos la configuración. 
<p align="center">
  <img src="https://s4.postimg.org/uf8nfm2pp/image.png" width="400" />
</p>

En la pestaña **main**, agregamos un Base directory dando clic en **Browse Workspace** y agregamos **marlo-web**.
En **Goals** agregamos **tomcat7:run**

<p align="center">
  <img src="https://s4.postimg.org/uwlzje38d/image.png" width="400" />
</p>
Posteriormente ejecutamos el Proyecto y hemos configurado las herramientas para el desarrollo de MARLO.





