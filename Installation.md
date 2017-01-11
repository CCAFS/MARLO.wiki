# MARLO DEVELOPMENT TOOLS CONFIGURATION MANUAL

***

> ## Table of Contents
1. **[Spring Tool Suite](#spring-tool-suite)**
2. **[Maven Installation](#Maven Installation)**
3. **[ STS Conventions](#convenciones-en-sts)**
 1. **[Formatter](#formatter)**
 2. **[Imports](#imports)**
 3. **[Save Actions](#save-actions)**
 4. **[Code Template configuration](#configuración-de-code-template)**
 5. **[Other configurations](#otras-configuraciones)**
4. **[MySQL Configuration](#configuración-de-mysql)**
5. **[STS GitHub configuration](#configuración-de-github-en-sts)**
6. **[Configuring Maven in STS](#configuración-de-maven-en-sts)**
7. **[Configuring SSL certificate](#configuración-del-certificado-ssl)**
8. **[Properties file Configuration](#configuración-del-archivo-de-propiedades)**
> 9. **[Run configuration](#configuración-de-arranque)**

***


In this manual you will find the use of the basic tools used for the development of MARLO application. Tools for setting up your local environment are:

- Spring Tool Suite.
- Maven.
- Freemarker.

# Spring Tool Suite
Spring Tool Suite (STS) is an application development framework built from Eclipse, it provides a work environment based on the model view-controller.

To install Eclipse STS, initially check if you have installed a latest version of Java SE Development Kit (JDK); 7u is recommended or higher; if you do not have, you must download the latest version on the official website and then install it using the instructions on the following website.

http://www.oracle.com/technetwork/es/java/javase/downloads/index.html

Once the JDK is installed, proceed to download the Spring STS tool, entering to the official website https://spring.io/tools/sts where you will be able to download the current version of the  installation package, depending on the choice of your machine architecture (32 or 64 bit).


<p align="center">
  <img src="https://s4.postimg.org/paxibuen1/image.png" width="800" />
</p>

Once you have downloaded the installation file, proceed to unzip the .zip file, with the unzip tools (Winzip, 7-zip etc.). After you have unzipped, save it in a safe location as this will contain the files necessary for the implementation of the platform.

For easy file location, it is recommended to create a shortcut to the desktop application, search this path \spring-tool-suite-3.8.1.RELEASE-e4.6-win32-x86_64\sts-bundle\sts-3.8.1.RELEASE and create a shortcut to the desktop of STS.exe file.

<p align="center">
  <img src="https://s4.postimg.org/g1exmv1ql/image.png" width="800" />
</p>

This makes it easier to access the program from your desktop, open the STS file, which will display the following welcome application interface.

<p align="center">
  <img src="https://s4.postimg.org/tp9knpmm5/ccc.png" width="800" />
</p>

# Maven Installation.

Once you have configured STS, proceed to configure Maven, the tool used for versioning of libraries and application packaging. Install it using the following steps:

- Download the installation file from the official website, https://archive.apache.org/dist/maven/maven-3/ and choose the version 3.3.3.

<p align="center">
  <img src="https://s3.postimg.org/ghdscvzk3/image.png" width="800" />
</p>

- Unzip the file to a folder where you can save it, it is recommended to save it in the filesystem under path **C: \ Program Files \ Apache Software Foundation \ apache-maven-3.3.3**.

- Then configure the system environment variables by right clicking on **My Computer -> Properties -> Advanced Settings -> Environment Variables**

<p align="center">
  <img src="https://s4.postimg.org/sb9se10rh/image.png" width="800" />
</p>

Once on the previous window, set **M2_HOME** and **M2** variables of the **Maven** tool.

In windows there are two types of **environment variables**: user variables and system variables.

**System variables** are always set when a user logs on and can not be changed by any user.

**User variables**: take precedence on system variables, the user must add, modify or delete them. They have an exceptional rule precedence over the **PATH** variable, this is necessary for the proper functioning of the application, and is constructed from the concatenation of the **system variables + user variables**. 

**User variables**: variables take precedence over system, the user must add, modify or delete them. They have an exceptional rule of precedence with respect to the **PATH** variable, this is necessary for the proper functioning of the application, and is constructed from the concatenation of the **system variable + user variable**.

To setup project user variables are changed.

To configure them perform the following steps:

1. Confirm that the JAVA_HOME variable is functioning properly by reviewing if user variable is created with the correct path of JDK. If this was not created, proceed to configure it.
<p align="center">
  <img src="https://s4.postimg.org/l2we1e0z1/image.png" width="400" />
</p>

2. After, create the user variable **M2_HOME** by clicking on **NEW**, where there options for entering values. In the Variable name field, enter **M2_HOME** and enter your **Maven** installation path in the Variable value field as shown in the figure below.
<p align="center">
  <img src="https://s4.postimg.org/th4aulyl9/image.png" width="400" />
</p>

3. For the user variable **M2**, perform the above steps.
<p align="center">
  <img src="https://s3.postimg.org/tynmxo62r/image.png" width="400" />
</p>

4. Add the **PATH** variable and add the same variable **M2**.
<p align="center">
  <img src="https://s4.postimg.org/umh8qzax9/image.png" width="400" />
</p>

Finally confirm if **Maven** is installed on your system, open the Windows **cmd** console and type the command **mvn --version** as shown in the figure below.

<p align="center">
  <img src="https://s3.postimg.org/ufgza3brn/image.png" width="400" />
</p>

# STS Conventions.

Conventions in the development of MARLO application, are used to manage a standard coding of the content of our STS, they will be governed by parameters that have been initially established; these parameters indicate indentation of code, naming of the variables and format of comments, among others. Now let us demonstrate the procedure for setting these conventions.

## Formatter

### Editor Java.

The process consists of importing certain established styles in the application code, to import these styles do the following process:

Go to **Window-Preferences->Java>Code Style->Formatter**

<p align="center">
  <img src="https://s3.postimg.org/c31lecgs3/image.png" width="800" />
</p>

Then import the file containing the code style to use, by clicking on import button and **import** the file **CCAFS-java-style-config.xml file.**

<p align="center">
  <img src="https://s4.postimg.org/4i9w6kd4t/image.png" width="800" />
</p>

Then the Java convention that we have imported appears, click on OK.



For JavaScript perform the above process/steps, but change the configuration path. **Window-Preferences->JavaScript>Code Style->Formatter** and import the file the **ccafs-javascript-style.xml.**

### Web Editor.
For this enter the path **Window-Preferences->Web>CSS Files**, where we edit the following options:

Modify the **Encoding** option ISO 10646/Unicode(UTF-8)

<p align="center">
  <img src="https://s3.postimg.org/8tnachszn/image.png" width="800" />
</p>

### Web CSS Editor.

Enter the path **Window-Preferences->Web->CSS->Editor**, and edit the following options:

- In the **Formatting** block, set **Line width** option to 120; then select the three checkboxes (**Insert line, Insert whitespace and disable**), then select the **Indent using spaces** option and finally set **Indentation size** to 2.

- In the **style Capitalization** block, select the following options.

Block **Identifier-> Uppercase** option
Block **Type selections-> Lowercase** option
Block **Property name->  Lowercase** option
Bock **Property value-> Lowercase** option


<p align="center">
  <img src="https://s4.postimg.org/ex04e5dst/image.png" width="800" />
</p>


## Imports

The process consists of organizing the order the imported classes in the Java code. To do this follow these steps:

Go to **Window->Preferences->Java>Code Style->Organize Imports**

Click on the **Import** button, then import the attachment **CCAFS-java-style.importorder**.

Then review the configured options.

<p align="center">
  <img src="https://s3.postimg.org/u42q6q32b/image.png" width="800" />
</p>

## Save Actions

This process will help us save automatic code corrections once you save. Go to path **Window-Preferences->Java->Editor->Save Actions**, enable **Format source code -> Format all lines**. Then enable **Additional actions**, then click the configure button, modify the path of each of the options. In the pop-up window **Additional Save Actions**, modify options on each window tab.

### Java Save Actions

#### Code Organizing

- Select the checkbox **Correct indentation**.
- Select the **Sort members** checkbox.
- Then click **OK** button.

<p align="center">
  <img src="https://s4.postimg.org/hw29oyqwt/image.png" width="800" />
</p>

#### Code Style

- In the **Control statements** block select the checkbox **“Use blocks in if/while/for/do statements”-  Always** option.

- In the expressions block uncheck the **“Use parentheses in expressions’** checkbox  and check the **‘Convert for loops to enhanced’**.

- In blocks **“Variable declarations”** and **“Functional interfaces”** leave the default options.

<p align="center">
  <img src="https://s3.postimg.org/khbvdyx1f/image.png" width="800" />
</p>

#### Member Accesses

-In the **‘Non static accesses’** block, select the **‘Use this qualifier for method accceses’** option and then **‘Always’** option.
‘**Always**’.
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





