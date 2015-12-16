This guide assumes that you have completed the Get Started Guide, or who is familiar with what it described.

To create a new language module is necessary to create a service that implements the language API REST. Any particular technology is imposed, but Spring MVC is recommended, as it would use the core of IDEAS, extending [[BaseLanguageController]] and using the Java object models (and their corresponding JSON transformations). See [[AppResponse]], [[AppAnnotations]] and [[language_manifest sample json]].

The most practical process is to use one of the existing modules, such as the basic language module, but there are more modules that can meet better your requirements. However, this guide also covers the creation of a project from scratch, obtaining at the end a basic functional project. At the end of this page you can find the project in zip format.

Simple creation process
============================

1. Use module [ideas-module-sample](https://github.com/isa-group/ideas-module-sample) as an example, it supports files of format: *.sample*.
2. If we consider the language "ideas-language-sample", in *src/main/webapp/WEB-INF/classes* we will find:
  1. Directory [modes] that includes all syntax highlighters (javascript) required by Ace editor.
  2. File [language_manifest.json] that specifies the features, operations and formats supported by the language module.
3. On *ideas-language-sample/src/main/java/es.us.isa.ideas.controller.sample* you will find the controller that should be implemented with the minimal functionality. It contains 3 methods:
  1. **executeOperation():** implements analysis operations.
  2. **checkLanguage():** implements parsing to ensure that the language is well formed in terms of syntax.
  3. **convertFormat():** implements the conversion between formats of the same language, eg html-xml.

All methods must be return an *AppResponse* object.

Detailed creation process (Eclipse)
================================

In this guide we will create a language module from scratch. Our project structure will be as follows:
-   ideas-sample-module (POM)
    -   languages/sample-language (WAR)

It is a language dummy, since the only aim of the guide is to understand the process of creating a project.

Create project
--------------

- Create a new Maven project: File > New > Other > Maven Project.
- Mark the "Create a single project (skip archetype selection)".
- Set "Packaging" to POM. Use the following example parameters:

![](https://raw.githubusercontent.com/wiki/isa-group/ideas-studio/resources/img/MavenConf.png)

-   Click "Finish"
-   Modify "pom.xml" in order to:
    - Specify the desired modules structure.
    - Specify the encoding.


```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>es.us.isa.ideas.module</groupId>
    <artifactId>ideas-module-sample</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>
    <name>ideas-module-sample</name>

    <modules>
        <module>languages/ideas-language-sample</module>
    </modules>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```

Structure
----------

En este punto hay que añadir el subproyecto, configurarlo y añadir los documentos necesarios para el correcto funcionamiento del módulo. La estructura necesaria aparece a continuación, con los archivos destacados marcados en negritas y numerados, para poder entrar en detalle más tarde:

-   ideas-module-sample
    -   pom.xml
    -   languages
        -   ideas-language-sample
            -   **pom.xml** (1)
            -   src
                -   main
                    -   java
                    -   resources
                    -   webapp
                        -   META-INF
                        -   WEB-INF
                            -   classes
                                -   **language_manifest.json** (2)
                                -   modes
                                    -   **mode-sample.js** (3)
                                -   config
                                    -   **security.xml** (4)
                                -   lib
                                -   **mvc-dispatcher-servlet.xml** (5)
                                -   **web.xml** (6)
                -   test
                    -   java
                    -   resources

### (1) pom.xml

Este es el POM del subproyecto. Aquí habrá que configurar el subproyecto en sí, incluyendo cualquier dependencia y repositorio necesario. Se pueden ver ejemplos complejos en alguno de los módulos existentes (ver [[Estructura y repositorios de los proyectos]]), pero para este ejemplo bastará con el siguiente POM:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>es.us.isa.ideas.module</groupId>
		<artifactId>ideas-module-sample</artifactId>
		<version>1.0.0</version>
		<relativePath>./../../pom.xml</relativePath>
	</parent>
        
        <groupId>es.us.isa.ideas.module.sample</groupId>
	<artifactId>ideas-language-sample</artifactId>
	<packaging>war</packaging>

	<!-- Properties -->
	<properties>
		<ideas-base-module.version>0.7</ideas-base-module.version>
		<aml.version>0.9.1-SNAPSHOT</aml.version>
		<java.version>1.7</java.version>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
	</properties>

	<repositories>

		<repository>
			<id>org.springframework.maven.release</id>
			<name>Spring Maven Release Repository</name>
			<url>http://repo.springsource.org/release</url>
		</repository>

		<repository>
			<id>central</id>
			<url>http://repo.maven.apache.org/maven2</url>
		</repository>

		<!-- IDEAS repository -->
		<repository>
			<id>ideas-base-module</id>
			<url>https://github.com/isa-group/ideas-base-module</url>
		</repository>

	</repositories>

	<dependencies>

		<!-- IDEAS Dependencies -->
		<dependency>
			<groupId>es.us.isa.ideas</groupId>
			<artifactId>ideas-base-module</artifactId>
			<version>${ideas-base-module.version}</version>
		</dependency>

		<!-- Javax -->
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>servlet-api</artifactId>
			<version>2.5</version>
		</dependency>

		<dependency>
			<groupId>es.us.isa</groupId>
			<artifactId>aml</artifactId>
			<version>${aml.version}</version>
		</dependency>

		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.11</version>
		</dependency>

		<dependency>
			<groupId>org.antlr</groupId>
			<artifactId>antlr4-runtime</artifactId>
			<version>4.5</version>
			<scope>compile</scope>
		</dependency>

	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.2</version>
				<configuration>
					<source>${java.version}</source>
					<target>${java.version}</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
```

### (2) language_manifest.json

Este documento describe el lenguaje con el que se va a trabajar. Se puede profundizar estudiando el modelo de la [[API REST]], mirando un [[Ejemplo de “language_manifest.json”]] más completo, leyendo el apartado de diseño de la página principal de la wiki, o estudiando alguno de los módulos existentes.

Para nuestro ejemplo, diseñaremos un lenguaje para ficheros con extensión **.sample**, con un solo formato “**sample**”. Supondremos que existe un modo de sintaxis de Ace **mode-sample.js** definido como **ace/mode/sample**. En esta guía no se cubrirá la implementación de un nuevo modo de Ace. Para ello hay que dirigirse a http://ace.c9.io/. También tendrá una operación sobre el lenguaje identificada por **test** que se limitará a mostrar en *consola* la respuesta del servidor.

```json
{
    "id": "ideas-sample-language",
    "extension": "sample",
    "name": "SampleDoc",
    "formats": [
        {
            "format": "sample_format",
            "editorModeId": "ace/mode/sample",
            "_editorModeURI": "mode-sample.js",
            "editorThemeId": "ace/theme/sample",
            "_editorThemeURI": "theme-sample.js",
            "checkLanguage": "false"
        }
    ],
    "operations": [
        {
            "id": "test",
            "name": "Test this document",
            "data": {},
            "_remoteExecution": "true",
            "action": "function(operation, fileUri, result) {console.log(result);}"
        }

    ],
    "templateProjects": null,
    "templateFiles": null,
    "inspectorLoader": "function(loader, format) {}"
}
```

### (3) mode-sample.js

Dentro de *modes*, deben existir los modos de sintaxis de Ace. Como se ha mencionado anteriormente, esta guía no cubrirá su implementación, para ello deberá consultar la documentación incluida en el sitio del editor: https://ace.c9.io/#nav=higlighter.

### (4) security.xml

Para nuestro ejemplo nos bastaría con utilizar el existente [[Ejemplo de configuración de seguridad para módulos de lenguaje]].

### (5) mvc-dispatcher-servlet.xml

A continuación se muestra la configuración del servlet de Spring MVC:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:jpa="http://www.springframework.org/schema/data/jpa"
       xmlns:tx="http://www.springframework.org/schema/tx" xmlns:security="http://www.springframework.org/schema/security"
       xsi:schemaLocation="
            http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
            http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd
	    http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
	    http://www.springframework.org/schema/data/jpa http://www.springframework.org/schema/data/jpa/spring-jpa-1.1.xsd
	    http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.2.xsd
	    http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security-3.2.xsd            
	">

    <context:component-scan base-package="es.us.isa.ideas.controller" />
	
    <mvc:resources mapping="/**" location="/"/>

    <mvc:annotation-driven />

</beans>
```

### (6) web.xml

El contenido del fichero *web.xml* para este proyecto sería el siguiente:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- * web.xml * * Copyright (C) 2012 Universidad de Sevilla * * The use 
of this project is hereby constrained to the conditions of the * TDG Licence, 
a copy of which you may download from * http://www.tdg-seville.info/License.html -->
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" id="WebApp_ID" version="2.5">
    <display-name>ideas-language-sample</display-name>
    <servlet>
        <servlet-name>mvc-dispatcher</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>mvc-dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/mvc-dispatcher-servlet.xml</param-value>
    </context-param>
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>
</web-app>
```
      

Actualización proyecto
----------------------

-   Una vez realizados los cambios en la estructura y configuración, hay que ejecutar Update Project: botón secundario sobre el proyecto &gt; Maven &gt; **Update Project**
-   Importar subproyecto en el workspace (si no existiera ya): File &gt; Import &gt; Existing Maven Projects

![](https://raw.githubusercontent.com/wiki/isa-group/ideas-studio/resources/img/importMavenProject.png)


Crear controlador para soportar lenguaje
----------------------------------------

-   Crear un paquete, por ejemplo, es.us.isa.ideas.controller.sample (**¡OJO!** Tal y como se ha configurado el servlet de Spring MVC en el apartado anterior, el paquete siempre debe empezar por **es.us.isa.ideas.controller**)
-   Crear una clase para soportar el lenguaje que extienda a [[BaseLanguageController]]:

```java
    package es.us.isa.ideas.controller.sample;

import es.us.isa.ideas.module.common.AppResponse;
import es.us.isa.ideas.module.common.AppResponse.Status;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

import es.us.isa.ideas.module.controller.BaseLanguageController;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
@RequestMapping("/language")
public class SampleLanguageController extends BaseLanguageController {

    @RequestMapping(value = "/operation/{id}/execute", method = RequestMethod.POST)
    @ResponseBody
    @Override
    public AppResponse executeOperation(String id, String content, String fileUri, String auxArg0) {

        AppResponse appResponse = new AppResponse();
        appResponse.setFileUri(fileUri);

        if (id.equals("test")) {
            String key = "hello world";
            if (content.toLowerCase().contains(key)) {
                appResponse.setHtmlMessage("<pre><b>This is a valid document.</b></pre>");
                appResponse.setStatus(Status.OK);
            } else {
                appResponse.setHtmlMessage("<pre><b>This is an invalid document.</b><br>Please, add the string \"" + key + "\" to validate your document.</pre>");
                appResponse.setStatus(Status.OK_PROBLEMS);
            }
        }

        return appResponse;
    }

    @RequestMapping(value = "/format/{format}/checkLanguage", method = RequestMethod.POST)
    @ResponseBody
    @Override
    public AppResponse checkLanguage(String id, String content, String fileUri) {
        throw new UnsupportedOperationException("Not implemented yet.");
    }

    @RequestMapping(value = "/convert", method = RequestMethod.POST)
    @ResponseBody
    @Override
    public AppResponse convertFormat(String currentFormat, String desiredFormat, String fileUri, String content) {
        throw new UnsupportedOperationException("Not implemented yet.");
    }

}
```

Tal y como se detalla en la [[API REST]], es responsabilidad del desarrollador dar una implementación a los 3 métodos, devolviendo siempre un objeto de tipo AppResponse.

Despliegue del módulo
---------------------

Los módulos están pensados para desplegarse en conjunto con IDEAS-Studio, aunque para probarlo basta con desplegarlo por separado. Para este ejemplo usaremos simplemente el navegador web para comprobar que el módulo funciona correctamente. También se podría usar alguna aplicación para probar interfaces REST, por ejemplo POSTMAN: https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm

### Prueba en servidor embebido de Eclipse

-   Crear un nuevo servidor tomcat o usar uno existente.
-   Añadir el módulo sample-language.
-   Realizar un Maven Install para compilar los cambios.
-   Ejecutar servidor embebido
-   En una ventana de navegador, introducir: https://localhost:8181/sample-language/language
-   Debe devolver una respuesta en JSON con la estructura del lenguaje:

![](https://raw.githubusercontent.com/wiki/isa-group/ideas-studio/resources/img/languageResponse.png)

En este punto ya está implementado un módulo sencillo. A partir de aquí es necesario implementar los puntos concretos de la [[API REST]] según sea necesario.

# Integration & testing

First, you have to setup git to use the *[gitignore_global](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#gitignore_global)* gitignore file.

1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) containing the information of the new module:
  * **issue name**: "[new module] ideas-module-<module id>".
  * **issue description**: Include collaborator(s) account username(s) of github.

2. When release manager has created the new github repository, he will give you the new repository information via issue response. You will have to commit your changes to this repository.

3. When you have finished working on the module, create module tests:  
  To create a json-based module test, create a new empty controller that extends from _BaseTestModuleController_. This controller will use the default configuration, so it is required that you comply with this structure:
  * Create a package _tests_ under _src/main/resources/_ folder.
    * Create a new file called _tests.json_.
  * Create a package _tests.resources_ 
    * Put here your resource files. [Example of test structure](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#example-of-test-structure). 
    
  According to the _tests.json_ file [(example of _tests.json_)](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#example-of-testsjson-from-iagree-template-language), you have to specify a test block for each module operation. Each block has 6 parameters:
  * **id**: operation id.
  * **description**: description of the module operation to test.  
  * **opUri**: module operation URI (it usually follows this pattern: _/language/operation/[operation id]/execute_).
  * **opMethod**: http method of the operation controller (_GET_, _POST_, etc.).
  * **parameters**: specified parameters for the module operation.
    * **id**: operation id.
    * **content**: this field is not required since here we will load the content of the _fileUri_ parameter automatically.
    * **fileUri**: URI of the resource file required by this test. (it has to follow this pattern: _/tests/resource/[file extension]/[file name]_.
    * **[auxArg0]**: OPTIONAL. Define the auxiliar resource file required by this test. (it has to follow this pattern: _/tests/resource/[file extension]/[file name]_.
  * **results**: it contains the valid response returned by the _executeOperation_ method of your language controller. If more than one are specified, new response will be compared with each one.
    * **status**: response status (_OK_, _OK_PROBLEMS_, etc.).
    * **message**: response message.
    * **htmlMessage**: response message with html content.
    * **data**: data returned by executing this operation.
    * **context**: response context.
    * **fileUri**: URI of the resource file used by this operation.
    * **annotations**: annotations information to show in the editor.
    * **customStruct**: additional custom structure data.

4. In the _ideas-studio_ project, update the _studio-configuration_ file by adding the new module information in the _languages_ section:
  * **Module ID**, i.e. "iagree-template-language".
  * **Module URI**, i.e. "/ideas-iagree-template-language".

5. Open a Pull Request to commit the new studio-configuration.

6. Send module WAR to release manager.

## Attached

### gitignore_global

```text
#Ignore files build by Eclipse/Netbeans
.classpath
.project
.DS_Store
.gitignore
.settings/
target/
*develop-configuration.json
*nb-configuration.xml
#ignore thumbnails created by windows
Thumbs.db
#Ignore files build by Visual Studio
*.obj
*.exe
*.pdb
*.user
*.aps
*.pch
*.vspscc
*_i.c
*_p.c
*.ncb
*.suo
*.tlb
*.tlh
*.bak
*.cache
*.ilk
*.log
*.dll
*.lib
*.sbr
```
### Example of _tests.json_ (from ideas-language-sample)
```json
[
    {
        "id": "test",
        "description": "Test this document",
        "opUri": "/language/operation/test/execute",
        "opMethod": "POST",
        "parameters":
                {
                    "id": "test",
                    "content": "",
                    "fileUri": "/tests/resource/sample/doc1"
                },
        "results": [
            {
                "status": "OK",
                "message": null,
                "htmlMessage": "<pre><b>This is a valid document.</b></pre>",
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/sample/doc1",
                "annotations": null,
                "customStruct": null
            }
        ]
    }
]
```

### Example of test structure

![test structure](https://i.gyazo.com/3bad35de61dc94aaabd13a8fe52e721a.png)