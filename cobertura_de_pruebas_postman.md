# Cobertura de pruebas

## Contenido

* Verificación de dependencias
* Creación de test de integración
* Verificación de test y configuración de arquillian

## Verificación de dependencias

Para lograr el reporte de cubrimiento vamos a utilizar arquillian, jacoco y sonar.
Utilizaremos **arquillian** para crear el war de la aplicación y correr las colecciones postman dentro de un test
**jacoco** es un sensor que se encargará de reportar el cubrimiento al monitorear las clases que se activan con el request
**sonar** presentará los resultados del monitoreo de Jacoco sensor 

**Configuración de pom**

Se deben verificar las dependencias según las funcionalidades que le desee dar a sus pruebas. 

Ejemplo 

`pom.xml`
```html
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>co.edu.uniandes.csw.bakery</groupId>
    <artifactId>bakery</artifactId>
    <name>Bakery</name>
    <packaging>pom</packaging>
    <version>0.1.0</version>
    <modules>
        <module>bakery-logic</module>
        <module>bakery-api</module>
    </modules>
    <repositories>
        <repository>
            <id>csw-releases</id>
            <name>csw release</name>
            <url>http://157.253.238.75:8081/content/repositories/releases/</url>
        </repository>
    </repositories>  
    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <sonar.host.url>http://157.253.238.75:9000</sonar.host.url>
        <sonar.sourceEncoding>${project.build.sourceEncoding}</sonar.sourceEncoding>
        <sonar.exclusions>src/main/webapp/bower_components/**</sonar.exclusions>
    </properties>
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.jboss.arquillian</groupId>
                <artifactId>arquillian-bom</artifactId>
                <version>1.1.11.Final</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>org.eclipse.persistence</groupId>
                <artifactId>org.eclipse.persistence.moxy</artifactId>
                <version>2.6.1</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
    <dependencies>
        <!-- https://mvnrepository.com/artifact/org.glassfish.embedded/maven-embedded-glassfish-plugin -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope> 
        </dependency>
        <dependency>
            <groupId>org.jboss.arquillian.junit</groupId>
            <artifactId>arquillian-junit-container</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.glassfish.main.extras</groupId>
            <artifactId>glassfish-embedded-all</artifactId>
            <version>4.1</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.jboss.arquillian.container</groupId>
            <artifactId>arquillian-glassfish-embedded-3.1</artifactId>
            <version>1.0.0.CR4</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>uk.co.jemos.podam</groupId>
            <artifactId>podam</artifactId>
            <version>6.0.2.RELEASE</version>
        </dependency>
        <dependency>
            <groupId>org.jboss.shrinkwrap.resolver</groupId>
            <artifactId>shrinkwrap-resolver-depchain</artifactId>
            <scope>test</scope>
            <type>pom</type>
        </dependency>   
    </dependencies>
    <build>
        <plugins> 
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.7.6.201602180812</version>        
                <executions>
                    <execution>
                        <goals>  
                            <goal>prepare-agent</goal>
                            <goal>prepare-agent-integration</goal>
                            <goal>report</goal>
                            <goal>report-integration</goal>    
                        </goals>
                    </execution>
                </executions>
            </plugin>  
               <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-failsafe-plugin</artifactId>
                <version>2.19.1</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>integration-test</goal>
                            <goal>verify</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>

            <plugin>
                <groupId>org.sonarsource.scanner.maven</groupId>
                <artifactId>sonar-maven-plugin</artifactId>
                <version>3.2</version>
                <executions>
                    <execution>
                        <id>sonar-report</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>sonar</goal>
                            
                        </goals>
                        <configuration>
                            <tasks>
                                <echo>sonar-report</echo>                            
                            </tasks>
                        </configuration>
                    </execution>
                </executions>
            </plugin>  
   </plugins>
    </build>
</project>

```
## Creación de test de integración

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package co.edu.uniandes.csw.bakery.tests.postman;

import co.edu.uniandes.csw.bakery.resources.BakerResource;
import java.io.BufferedReader;
import java.io.File;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.util.logging.Logger;
import org.jboss.arquillian.container.test.api.Deployment;
import org.jboss.arquillian.junit.Arquillian;
import org.jboss.shrinkwrap.api.ShrinkWrap;
import org.jboss.shrinkwrap.api.spec.WebArchive;
import org.jboss.shrinkwrap.resolver.api.maven.Maven;
import org.junit.Test;
import org.junit.runner.RunWith;

/**
 *
 * @author Asistente
 */
@RunWith(Arquillian.class)
public class BakerIT {
    
    @Deployment(testable = false)
    public static WebArchive createDeployment() {
        return ShrinkWrap.create(WebArchive.class,"bakery-api.war")
                // Se agrega las dependencias
                .addAsLibraries(Maven.resolver().loadPomFromFile("pom.xml")
                        .importRuntimeDependencies().resolve()
                        .withTransitivity().asFile())
                // Se agregan los compilados de los paquetes de servicios
                .addPackage(BakerResource.class.getPackage())
                // El archivo que contiene la configuracion a la base de datos.
                .addAsResource("META-INF/persistence.xml", "META-INF/persistence.xml")
                // El archivo beans.xml es necesario para injeccion de dependencias.
                .addAsWebInfResource(new File("src/main/webapp/WEB-INF/beans.xml"))
                // El archivo shiro.ini es necesario para injeccion de dependencias
                .addAsWebInfResource(new File("src/main/webapp/WEB-INF/shiro.ini"))
                // El archivo web.xml es necesario para el despliegue de los servlets
                .setWebXML(new File("src/main/webapp/WEB-INF/web.xml"));
                 
    }   
    @Test 
    public void postman(){
    
        try {              
            Process process = Runtime.getRuntime().exec("/Users/Asistente/Documents/jenkins/workspace/Bakery-
            head/Bakery/bakery-api/run.bat");
            InputStream inputStream = process.getInputStream();
            BufferedReader bf= new BufferedReader(new InputStreamReader(inputStream));
            String line="";
            String ln;
            Logger log=Logger.getAnonymousLogger();
            
            while ((ln=bf.readLine()) != null) {
               log.info(ln);
                line=line.concat(ln);
            }
                
            inputStream.close();
            bf.close();
        } catch (IOException ioe) {
            ioe.printStackTrace();
        }
    }
    
}


```

En el test de la imagen anterior se utiliza `return ShrinkWrap.create(WebArchive.class,"bakery-api.war")` para crear el archivo war, el nombre ("bakery-api") debe coincidir con las peticiones de las colecciones postman.

`Ejemplo`
```javascript
{
  "id": "38405802-8de0-7d2a-6ac6-3bc59b162b42",
  "name": "bakery_dev",
  "values": [
    {
      "enabled": true,
      "key": "host",
      "value": "http://localhost:8080/bakery-api/api", // en el test bakery-api.war
      "type": "text"
    }
  ],
  "timestamp": 1491961929660,
  "_postman_variable_scope": "environment",
  "_postman_exported_at": "2017-04-12T01:59:44.703Z",
  "_postman_exported_using": "Postman/4.10.7"
}
```

 `Runtime.getRuntime().exec()`  para ejecutar el archivo .bat que contiene los comandos de `newman` y posteriormente capturar la salida del proceso en la consola de netbeans.
 
### Verificación de test y configuración de arquillian

Si al correr el test recibe `404 not found`, identifique el puerto donde se despliegan las pruebas, haciendo debug en su test.

 ![debug](https://github.com/Uniandes-isis2603/Templates_ListasChequeo/blob/master/imagenes/debug.png)

Si el puerto donde se despliegan las pruebas es diferente al que usted utilizó para las pruebas en postman puede agregar editar el puerto en el archivo de configuración de arquillian.

```html
<?xml version="1.0"?>
<!--
The MIT License (MIT)

Copyright (c) 2015 Los Andes University

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
-->
<arquillian xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://jboss.org/schema/arquillian"
            xsi:schemaLocation="http://jboss.org/schema/arquillian http://www.jboss.org/schema/arquillian/arquillian_1_0.xsd">
    <extension qualifier="webdriver">
        <property name="browser">firefox</property>
    </extension>
    <extension qualifier="graphene">
        <!-- https://docs.jboss.org/author/display/ARQGRA2/Graphene+Configuration -->
        <property name="waitGuardInterval">20</property>
        
    </extension>
    <container qualifier="glassfish-embedded"
               default="true">
        <configuration>
            <property name="bindHttpPort">8080</property> // puerto coincide con el de las colecciones postman
        </configuration>
    </container>
</arquillian>

```

  

 



