
Guía para crear un nuevo módulo
===============================

**En esta guía se presupone que se ha completado la [[Guía Get Started]], o que se es familiar con lo que en ella se describe.**

Para crear un nuevo módulo de lenguaje tan solo es necesario crear un servicio que implemente la [[API REST]] del lenguaje. No se impone ninguna tecnología concreta, aunque se recomienda usa Spring MVC, ya que permitiría utilizar el core de IDEAS, extendiendo a [[BaseLanguageController]] y utilizando los modelos Java de objetos (y su transformaciones correspondientes a JSON). Ver [[AppResponse]], [[AppAnnotations]] y [[Ejemplo de “language_manifest.json”]].

El proceso más práctico consiste en basarse en uno de los módulos existentes, por ejemplo el módulo básico de lenguaje, pero existen más módulos (ver [[Estructura y repositorios de los proyectos]]). Sin embargo, esta guía también se cubrirá la creación de un proyecto desde cero, obteniendo al final un proyecto funcional para usar de base. Al final de esta página se encuentra el proyecto en format zip.

Proceso sencillo de creación
============================

1.  Usar modulo “ideas-basic-language” como ejemplo, en el vienen ejemplos de lenguajes predeterminados que soportan los archivos *.txt*, *.html*, etc.
2.  Si tomamos como referencia el modulo “ideas-plaintext-language”, en *src/main/webapp/WEN-INF/classes* encontraremos:
    1.  Directorio [modes] donde se especifican los diferentes lenguajes a los que da soporte el módulo en clases JavaScript.
    2.  Archivo [language_manifest.json][modes] donde se especifican las características, operaciones y formatos que aporta el módulo del lenguaje.
    3.  (Hay que adaptar estos archivos según la funcionalidad que queramos implementar.) En *ideas-plaintext-language/src/main/java/es.us.isa.ideas.controller.plaintxt* se encuentra el controlador a implementar con la funcionalidad mínima, en él se especifican 3 métodos:
    4.  **executeOperation():** implementa la/las operaciones que se deben de realizar al cargar el lenguage.
    5.  **checkLanguage():** implementa un parseo para asegurarse que el lenguaje está bien empleado.
    6.  **convertFormat():** implementa la conversión entre formatos de un mismo lenguaje, ej: html-xml.

Todas las respuestas de los métodos mencionados deben devolver un objeto AppResponse.

Proceso Detallado (para Eclipse)
================================

En esta guía se creará un módulo con un lenguaje, siguiendo la
estructura de proyectos propuesta:

-   IDEAS-Sample-module (tipo pom)
    -   languages/sample-language (tipo war)

Se trata de un lenguaje dummy, ya que el objetivo de la guía es comprender el proceso de creación de un proyecto para un módulo.

Crear proyecto
--------------

-   Crear un nuevo proyecto Maven: File &gt; New &gt; Other &gt; Maven Project
-   Marcar la casilla "Create a simple project (skip archetype selection)
-   La configuración debe ser de tipo pom. Usar los siguientes parámetros de ejemplo:

!MavenConf.png!

-   Click en Finish
-   Modificar pom.xml para que:
    -   Especifique la estructura de módulos deseada
    -   Especifique la codificación.


<pre>
&lt;project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"&gt;
	
	&lt;modelVersion&gt;4.0.0&lt;/modelVersion&gt;
	&lt;groupId&gt;es.us.isa.ideas.sample&lt;/groupId&gt;
	&lt;artifactId&gt;samplemodule&lt;/artifactId&gt;
	&lt;version&gt;0.0.1-SNAPSHOT&lt;/version&gt;
	&lt;packaging&gt;pom&lt;/packaging&gt;
	&lt;name&gt;ideas-sample-module&lt;/name&gt;

	&lt;modules&gt;
		&lt;module&gt;languages/sample-language&lt;/module&gt;
	&lt;/modules&gt;
	
	&lt;properties&gt;
		&lt;project.build.sourceEncoding&gt;UTF-8&lt;/project.build.sourceEncoding&gt;
	&lt;/properties&gt;

&lt;/project&gt;
</pre>

Estructura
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

<pre>
&lt;project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"&gt;

	&lt;modelVersion&gt;4.0.0&lt;/modelVersion&gt;
	
	&lt;parent&gt;
		&lt;groupId&gt;es.us.isa.ideas.sample&lt;/groupId&gt;
		&lt;artifactId&gt;samplemodule&lt;/artifactId&gt;
		&lt;version&gt;0.0.1-SNAPSHOT&lt;/version&gt;
		&lt;relativePath&gt;./../../pom.xml&lt;/relativePath&gt;
	&lt;/parent&gt;
	
	&lt;groupId&gt;es.us.isa.ideas.module.language.sample&lt;/groupId&gt;
	&lt;artifactId&gt;sample-language&lt;/artifactId&gt;
	&lt;packaging&gt;war&lt;/packaging&gt;

	&lt;name&gt;sample-language&lt;/name&gt;

	&lt;!-- Properties --&gt;
	&lt;properties&gt;
		&lt;project.build.sourceEncoding&gt;UTF-8&lt;/project.build.sourceEncoding&gt;
    	&lt;project.reporting.outputEncoding&gt;UTF-8&lt;/project.reporting.outputEncoding&gt;
		&lt;!--- VERSIONING --&gt;
		&lt;java.version&gt;1.6&lt;/java.version&gt;
		&lt;ideas.version&gt;0.0.1-SNAPSHOT&lt;/ideas.version&gt;
	&lt;/properties&gt;
	
	&lt;!-- Repositories to download components and plugins --&gt;
	&lt;pluginRepositories&gt;
		&lt;pluginRepository&gt;
			&lt;id&gt;codehaus-snapshots&lt;/id&gt;
			&lt;url&gt;http://ci.repository.codehaus.org/&lt;/url&gt;
			&lt;releases&gt;
				&lt;enabled&gt;false&lt;/enabled&gt;
			&lt;/releases&gt;
			&lt;snapshots&gt;
				&lt;enabled&gt;true&lt;/enabled&gt;
			&lt;/snapshots&gt;
		&lt;/pluginRepository&gt;
	&lt;/pluginRepositories&gt;
	
	&lt;repositories&gt;

		&lt;repository&gt;
			&lt;id&gt;org.springframework.maven.release&lt;/id&gt;
			&lt;name&gt;Spring Maven Release Repository&lt;/name&gt;
			&lt;url&gt;http://repo.springsource.org/release&lt;/url&gt;
		&lt;/repository&gt;

		&lt;repository&gt;
			&lt;id&gt;central&lt;/id&gt;
			&lt;url&gt;http://repo.maven.apache.org/maven2&lt;/url&gt;
		&lt;/repository&gt;
		
		&lt;!-- IDEAS repository --&gt;
		&lt;repository&gt;
			&lt;id&gt;ideas&lt;/id&gt;
			&lt;url&gt;http://clinker.isagroup.es/nexus/content/repositories/ideas&lt;/url&gt;
		&lt;/repository&gt;


	&lt;/repositories&gt;
	
	&lt;dependencies&gt;

		&lt;!-- IDEAS Dependencies --&gt;
		&lt;dependency&gt;
			&lt;groupId&gt;es.us.isa.ideas&lt;/groupId&gt;
			&lt;artifactId&gt;ideas-core&lt;/artifactId&gt;
			&lt;version&gt;${ideas.version}&lt;/version&gt;
		&lt;/dependency&gt;
		
		&lt;dependency&gt;
			&lt;groupId&gt;es.us.isa.ideas.module.language&lt;/groupId&gt;
			&lt;artifactId&gt;iagree-common&lt;/artifactId&gt;
			&lt;version&gt;0.0.2-SNAPSHOT&lt;/version&gt;
		&lt;/dependency&gt;
		
	&lt;/dependencies&gt;
	
	&lt;!-- BUILD CONFIGURATION --&gt;
	&lt;build&gt;

		&lt;plugins&gt;
			&lt;!-- Maven Eclipse Plugin --&gt;
			&lt;plugin&gt;
				&lt;artifactId&gt;maven-eclipse-plugin&lt;/artifactId&gt;
				&lt;configuration&gt;
					&lt;wtpversion&gt;2.5&lt;/wtpversion&gt;
				&lt;/configuration&gt;
			&lt;/plugin&gt;
			&lt;plugin&gt;
				&lt;groupId&gt;org.apache.maven.plugins&lt;/groupId&gt;
				&lt;artifactId&gt;maven-compiler-plugin&lt;/artifactId&gt;
				&lt;version&gt;2.3.2&lt;/version&gt;
				&lt;configuration&gt;
					&lt;source&gt;${java.version}&lt;/source&gt;
					&lt;target&gt;${java.version}&lt;/target&gt;
				&lt;/configuration&gt;
			&lt;/plugin&gt;

		&lt;/plugins&gt;
	&lt;/build&gt;
&lt;/project&gt;
</pre>

### (2) language_manifest.json

Este documento describe el lenguaje con el que se va a trabajar. Se puede profundizar estudiando el modelo de la [[API REST]], mirando un [[Ejemplo de “language_manifest.json”]] más completo, leyendo el apartado de diseño de la página principal de la wiki, o estudiando alguno de los módulos existentes.

Para nuestro ejemplo, diseñaremos un lenguaje para ficheros con extensión **.sample**, con un solo formato “**sample_format**”. Supondremos que existe un modo de sintaxis de Ace **mode-sample.js** definido como **ace/mode/sample-mode**. En esta guía no se cubrirá la implementación de un nuevo modo de Ace. Para ello hay que dirigirse a http://ace.c9.io/. También tendrá una operación sobre el lenguaje identificada por **testSampleDocument** que se limitará a mostrar en un *alert* la respuesta del servidor.

<pre>
{
	id: "sample-language",
	extension: "sample",
    name: "Sample Language",
    formats: [
	    {
		    format: "sample_format",
		    editorModeId: "ace/mode/sample",
		    _editorModeURI: "mode-sample.js",
		    checkLanguage: "true" 
		}
	],
	operations: [
		{
			id: "testSampleDocument",
			name: "Test this document",
			data: {},
			_remoteExecution: "true",
			action: "function(result) {alert(result)}" 
		}
	],
	inspectorLoader: "function(loader, format) {}" 
}
</pre>

### (3) mode-sample.js

Dentro de *modes*, deben existir los modos de sintaxis de Ace. Como se ha mencionado anteriormente, esta guía no cubrirá su implementación, para ello deberá consultar la documentación incluida en el sitio del editor: https://ace.c9.io/#nav=higlighter.

### (4) security.xml

Para nuestro ejemplo nos bastaría con utilizar el existente [[Ejemplo de configuración de seguridad para módulos de lenguaje]].

### (5) mvc-dispatcher-servlet.xml

A continuación se muestra la configuración del servlet de Spring MVC:

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xmlns:mvc="http://www.springframework.org/schema/mvc" xmlns:jpa="http://www.springframework.org/schema/data/jpa"
xmlns:tx="http://www.springframework.org/schema/tx" xmlns:security="http://www.springframework.org/schema/security"
xsi:schemaLocation=
"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd http://www.springframework.org/schema/data/jpa http://www.springframework.org/schema/data/jpa/spring-jpa-1.1.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.2.xsd http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security-3.2.xsd"&gt;

	&lt;context:component-scan base-package="es.us.isa.ideas.controller" /&gt;
	
	&lt;mvc:annotation-driven /&gt;

&lt;/beans&gt;
</pre>

### (6) web.xml

El contenido del fichero *web.xml* para este proyecto sería el siguiente:

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" id="WebApp_ID" version="2.5"&gt;
  &lt;display-name&gt;ideas-sample-module&lt;/display-name&gt;
  &lt;servlet&gt;
    &lt;servlet-name&gt;mvc-dispatcher&lt;/servlet-name&gt;
    &lt;servlet-class&gt;org.springframework.web.servlet.DispatcherServlet&lt;/servlet-class&gt;
    &lt;load-on-startup&gt;1&lt;/load-on-startup&gt;
  &lt;/servlet&gt;
  &lt;servlet-mapping&gt;
    &lt;servlet-name&gt;mvc-dispatcher&lt;/servlet-name&gt;
    &lt;url-pattern&gt;/&lt;/url-pattern&gt;
  &lt;/servlet-mapping&gt;
  &lt;context-param&gt;
    &lt;param-name&gt;contextConfigLocation&lt;/param-name&gt;
    &lt;param-value&gt;/WEB-INF/mvc-dispatcher-servlet.xml&lt;/param-value&gt;
  &lt;/context-param&gt;
  &lt;listener&gt;
    &lt;listener-class&gt;org.springframework.web.context.ContextLoaderListener&lt;/listener-class&gt;
  &lt;/listener&gt;
&lt;/web-app&gt;
</pre>
      

Actualización proyecto
----------------------

-   Una vez realizados los cambios en la estructura y configuración, hay que ejecutar Update Project: botón secundario sobre el proyecto &gt; Maven &gt; **Update Project**
-   Importar subproyecto en el workspace (si no existiera ya): File &gt; Import &gt; Existing Maven Projects

!importMavenProject.png!


Crear controlador para soportar lenguaje
----------------------------------------

-   Crear un paquete, por ejemplo, es.us.isa.ideas.controller.sample (**¡OJO!** Tal y como se ha configurado el servlet de Spring MVC en el apartado anterior, el paquete siempre debe empezar por **es.us.isa.ideas.controller**)
-   Crear una clase para soportar el lenguaje que extienda a [[BaseLanguageController]]:

<pre>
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
</pre>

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

!languageResponse.png!

En este punto ya está implementado un módulo sencillo. A partir de aquí es necesario implementar los puntos concretos de la [[API REST]] según sea necesario.