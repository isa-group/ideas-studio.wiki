This guide assumes that you have completed the Get Started Guide, or who is familiar with what it described.

To create a new language module is necessary to create a service that implements the language API REST. Any particular technology is imposed, but Spring MVC is recommended, as it would use the core of IDEAS, extending [[BaseLanguageController]] and using the Java object models (and their corresponding JSON transformations). See [[AppResponse]], [[AppAnnotations]] and [[language_manifest sample json]].

The most practical process is to use one of the existing modules, such as the basic language module, but there are more modules that can meet better your requirements. However, this guide also covers the creation of a project from scratch, obtaining at the end a basic functional project. At the end of this page you can find the project in zip format.

Simple creation process
============================

1. Use module "ideas-basic-language" as an example, it supports files of differents formats: *.txt*, *.html*, etc.
2. If we consider the module "ideas-plaintext-language", in *src/main/webapp/WEB-INF/classes* we will find:
  1. Directory [modes] that includes all syntax highlighters (javascript) required by Ace editor.
  2. File [language_manifest.json] that specifies the characteristics, operations and formats supported by the language module.
3. On *ideas-plaintext-language/src/main/java/es.us.isa.ideas.controller.plaintxt* you will find the controller that should be implemented with the minimal functionality. It contains 3 methods:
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

- Create a new Maven project: File&gt;New&gt;Other&gt;Maven Project.
- Mark the "Create a single project (skip archetype selection)".
- Set "Packaging" to POM. Use the following example parameters:

![](https://raw.githubusercontent.com/wiki/isa-group/ideas-studio/resources/img/MavenConf.png)

-   Click "Finish"
-   Modify "pom.xml" in order to:
    - Specify the desired modules structure.
    - Specify the encoding.


```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	
	<modelVersion>4.0.0</modelVersion>
	<groupId>es.us.isa.ideas.sample</groupId>
	<artifactId>samplemodule</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>pom</packaging>
	<name>ideas-sample-module</name>

	<modules>
		<module>languages/sample-language</module>
	</modules>
	
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
	</properties>

</project>
```

Structure
----------

En este punto hay que añadir el subproyecto, configurarlo y añadir los documentos necesarios para el correcto funcionamiento del módulo. La estructura necesaria aparece a continuación, con los archivos destacados marcados en negritas y numerados, para poder entrar en detalle más tarde:

-   samplemodule
    -   pom.xml
    -   languages
        -   sample-language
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
		<groupId>es.us.isa.ideas.sample</groupId>
		<artifactId>samplemodule</artifactId>
		<version>0.0.1-SNAPSHOT</version>
		<relativePath>./../../pom.xml</relativePath>
	</parent>
	
	<groupId>es.us.isa.ideas.module.language.sample</groupId>
	<artifactId>sample-language</artifactId>
	<packaging>war</packaging>

	<name>sample-language</name>

	<!-- Properties -->
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    	<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<!--- VERSIONING -->
		<java.version>1.6</java.version>
		<ideas.version>0.0.1-SNAPSHOT</ideas.version>
	</properties>
	
	<!-- Repositories to download components and plugins -->
	<pluginRepositories>
		<pluginRepository>
			<id>codehaus-snapshots</id>
			<url>http://ci.repository.codehaus.org/</url>
			<releases>
				<enabled>false</enabled>
			</releases>
			<snapshots>
				<enabled>true</enabled>
			</snapshots>
		</pluginRepository>
	</pluginRepositories>
	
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
			<id>ideas</id>
			<url>http://clinker.isagroup.es/nexus/content/repositories/ideas</url>
		</repository>


	</repositories>
	
	<dependencies>

		<!-- IDEAS Dependencies -->
		<dependency>
			<groupId>es.us.isa.ideas</groupId>
			<artifactId>ideas-core</artifactId>
			<version>${ideas.version}</version>
		</dependency>
		
		<dependency>
			<groupId>es.us.isa.ideas.module.language</groupId>
			<artifactId>iagree-common</artifactId>
			<version>0.0.2-SNAPSHOT</version>
		</dependency>
		
	</dependencies>
	
	<!-- BUILD CONFIGURATION -->
	<build>

		<plugins>
			<!-- Maven Eclipse Plugin -->
			<plugin>
				<artifactId>maven-eclipse-plugin</artifactId>
				<configuration>
					<wtpversion>2.5</wtpversion>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>2.3.2</version>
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

Para nuestro ejemplo, diseñaremos un lenguaje para ficheros con extensión **.sample**, con un solo formato “**sample_format**”. Supondremos que existe un modo de sintaxis de Ace **mode-sample.js** definido como **ace/mode/sample-mode**. En esta guía no se cubrirá la implementación de un nuevo modo de Ace. Para ello hay que dirigirse a http://ace.c9.io/. También tendrá una operación sobre el lenguaje identificada por **testSampleDocument** que se limitará a mostrar en un *alert* la respuesta del servidor.

```json
{
        "id": "sample-language",
        "extension": "sample",
        "name": "Sample Language",
        "formats": [
            {
                "format": "sample_format",
                "editorModeId": "ace/mode/sample",
                "_editorModeURI": "mode-sample.js",
                "checkLanguage": "true"
            }
        ],
        "operations": [
            {
                "id": "testSampleDocument",
                "name": "Test this document",
                "data": {},
                "_remoteExecution": "true",
                "action": "function(result) {alert(result)}"
            }
        ],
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
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:jpa="http://www.springframework.org/schema/data/jpa"
xmlns:tx="http://www.springframework.org/schema/tx" xmlns:security="http://www.springframework.org/schema/security"
xsi:schemaLocation=
"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd http://www.springframework.org/schema/data/jpa http://www.springframework.org/schema/data/jpa/spring-jpa-1.1.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.2.xsd http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security-3.2.xsd">

	<context:component-scan base-package="es.us.isa.ideas.controller" />
	
	<mvc:annotation-driven />

</beans>
```

### (6) web.xml

El contenido del fichero *web.xml* para este proyecto sería el siguiente:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" id="WebApp_ID" version="2.5">
  <display-name>ideas-sample-module</display-name>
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

    import java.util.Map;
    import org.springframework.stereotype.Controller;
    import org.springframework.web.bind.annotation.RequestMapping;
    import es.us.isa.ideas.common.AppResponse;
    import es.us.isa.ideas.module.controller.BaseLanguageController;

    @Controller
    @RequestMapping("/language")
    public class SampleLanguageController extends BaseLanguageController {

        @RequestMapping(value = "/operation/{id}/execute", 
        method = RequestMethod.POST)
        @ResponseBody
        public AppResponse executeOperation(String id, String content, String fileUri, Map data) {
            // TODO Auto-generated method stub
            return null;
        }

        @RequestMapping(value = "/format/{format}/checkLanguage", method = RequestMethod.POST)
        @ResponseBody
        public AppResponse checkLanguage(String format, String content, String fileUri) {
            // TODO Auto-generated method stub
            return null;
        }

        @RequestMapping(value = "/convert", method = RequestMethod.POST)
        @ResponseBody
        public AppResponse convertFormat(String currentFormat, String desiredFormat, String fileUri, String content) {
            // TODO Auto-generated method stub
            return null;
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

### Integration & testing of new modules

1. Create a [new issue](https://github.com/isa-group/ideas-studio/issues/new) containing the information of the new module:
  * **label**: "new module".
  * **description**: module ID. 
  * _OPTIONAL_. Include collaborators.

2. When release manager has created the new github repository, he will give you the new repository information via issue response. You will have to commit your changes to this repository.

3. When you have finished working on the module, create module tests:  
  To create a json-based module test, create a new empty controller that extends from _BaseTestModuleController_. This controller will use the default configuration, so it is required that you comply with this structure:
  * Create a package _tests_ under _src/main/resources/_ folder.
    * Create a new file called _tests.json_. [Example of _tests.json_](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#example-of-testsjson-from-iagree-template-language).
  * Create a package _tests.resources_ 
    * Put here your resource files. [Example of test structure](https://github.com/isa-group/ideas-studio/wiki/Creating-a-new-module#example-of-test-structure). 
    
  According to the _tests.json_ file, you have to specify 6 parameters:
  * **id**: specify an id for this test case.
  * **description**: description of the module operation to test.  
  * **opUri**: module operation URI (it usually follows this pattern: _/language/operation/[operation id]/execute_)
  * **opMethod**: http method of the operation controller (_GET_, _POST_, etc.)
  * **parameters**: specified parameters for the module operation
    * **id**: module operation id.
    * **content**: this field is not required since here we will load the content of the _fileUri_ parameter automatically.
    * **fileUri**: URI of the resource file required by this test. (it has to follow this pattern: _/tests/resource/[file extension]/[file name]_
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

### Example of _tests.json_ (from iagree-template-language)
```json
[
    {
        "id": "valid",
        "description": "Execute the valid operation for a valid document",
        "opUri": "/language/operation/checkConsistency/execute",
        "opMethod": "POST",
        "parameters":
                {
                    "id": "checkConsistency",
                    "content": "",
                    "fileUri": "/tests/resource/at/iagree-core"
                },
        "results": [
            {
                "status": "OK",
                "message": "<pre><b>The document is consistent.</b></pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-core",
                "annotations": null,
                "customStruct": null
            }
        ]
    },
    {
        "id": "inconsistent",
        "description": "Execute the valid operation for an inconsistent document",
        "opUri": "/language/operation/checkConsistency/execute",
        "opMethod": "POST",
        "parameters":
                {
                    "id": "checkConsistency",
                    "content": "",
                    "fileUri": "/tests/resource/at/iagree-inconsistent"
                },
        "results": [
            {
                "status": "OK_PROBLEMS",
                "message": "<pre><b>The document is not consistent.</b>\n[C3, C2]</pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-inconsistent",
                "annotations": null,
                "customStruct": null
            },
            {
                "status": "OK_PROBLEMS",
                "message": "<pre><b>The document is not consistent.</b>\n[C2, C3]</pre>",
                "htmlMessage": null,
                "data": null,
                "context": null,
                "fileUri": "/tests/resource/at/iagree-inconsistent",
                "annotations": null,
                "customStruct": null
            }
        ]
    },
    ...
]
```

### Example of test structure

![iagree-template-language test structure](https://i.gyazo.com/3bad35de61dc94aaabd13a8fe52e721a.png)