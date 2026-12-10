# Gradle basics: build and test a Java project with the Wrapper :id=h-8a9ddb7d35f9

When a project includes gradlew, how do you find the JDK it uses, check which tests ran and locate its JAR? Build a small Java library that validates task titles, starting in an empty directory. The example uses JDK 17, Gradle 9.9.4, the Kotlin DSL and JUnit Jupiter. The taskboard example uses Maven and can be studied separately.

Related reading: [Maven basics](Maven基础.md) · [Modern Java](现代Java开发.md) · [JUnit testing](Junit单元测试&反射&注解.md)

## Identify the build tool, scripts and JDK :id=h-96a8cbc3c1ac

Gradle schedules compilation, testing and packaging according to task dependencies. Plugins supply tasks and conventions. In an existing project, run its Wrapper. It downloads the Gradle distribution specified in gradle/wrapper/gradle-wrapper.properties. Use `gradlew.bat` on Windows or `./gradlew` on macOS and Linux.

To generate a Wrapper from scratch, install a full JDK 17 and Gradle 9.9.4. Point JAVA_HOME at the JDK directory and add the JDK and Gradle bin directories to Path. In a new PowerShell window, check that the compiler is available and Gradle reports 9.9.4. Gradle’s own JVM and the toolchain for compiling and testing can be configured separately. Both use 17 here. [Installation](https://docs.gradle.org/9.9.4/userguide/installation.html) · [Java compatibility](https://docs.gradle.org/9.9.4/userguide/compatibility.html)

~~~powershell
java -version
javac -version
gradle --version
~~~

## Create four files in an empty directory :id=h-93608479dba9

Create a separate gradle-titles directory. Save the four UTF-8 files below at the indicated paths, relative to that directory. settings.gradle.kts identifies the build and names the root project. In a multi-project build, this is also where include registers subprojects.

**settings.gradle.kts**

~~~kotlin
rootProject.name = "task-titles"
~~~

**build.gradle.kts** configures the Java plugin, dependency repository, toolchain and test task. The script uses the Kotlin DSL while the application source stays in src/main/java. The JUnit BOM aligns library versions, and useJUnitPlatform() selects the test platform.

~~~kotlin
plugins {
    java
}

group = "dev.notes"
version = "1.0.0"

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

dependencies {
    testImplementation(platform("org.junit:junit-bom:5.13.4"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
~~~

**src/main/java/notes/TaskTitle.java**

~~~java
package notes;

public final class TaskTitle {
    private TaskTitle() {}

    public static String normalize(String title) {
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("A title is required");
        }
        return title.strip();
    }
}
~~~

**src/test/java/notes/TaskTitleTest.java**

~~~java
package notes;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class TaskTitleTest {
    @Test
    void trimsWhitespace() {
        assertEquals("Read", TaskTitle.normalize("  Read  "));
    }

    @Test
    void rejectsBlankTitles() {
        assertThrows(IllegalArgumentException.class, () -> TaskTitle.normalize("   "));
    }
}
~~~

## Pin the Wrapper and verify the build :id=h-d6adf2da3743

Run these commands at the root of gradle-titles. The first generates the Wrapper scripts and configuration and pins the official binary distribution’s SHA-256. Bootstrap once for a new project. For an existing Wrapper, start with the second command and use its pinned version. The first build needs access to the Gradle distribution server and Maven Central. [Wrapper guide](https://docs.gradle.org/9.9.4/userguide/gradle_wrapper.html) · [Release checksums](https://gradle.org/release-checksums/)

~~~powershell
gradle wrapper --gradle-version 9.9.4 --distribution-type bin --gradle-distribution-sha256-sum b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
.\gradlew.bat --version
.\gradlew.bat build
jar tf build/libs/task-titles-1.0.0.jar
~~~

Expect BUILD SUCCESSFUL. Open build/reports/tests/test/index.html and check that both tests passed. The JAR should contain notes/TaskTitle.class. Test classes and JUnit stay on the test classpath. Commit gradlew, gradlew.bat and both the JAR and properties in gradle/wrapper. The build and .gradle directories contain local output.

Change the first test’s expected value to Read! and build again. Compare the expected and actual values in the failure report, then restore the value and rebuild. If inputs and outputs are unchanged, some tasks on subsequent builds may be marked UP-TO-DATE.

## Map familiar Maven operations to Gradle tasks :id=h-4fd2ed9435d4

Maven reaches package through the preceding lifecycle phases. Gradle follows a task graph. With the Java plugin, build depends on check and assemble, which bring in test and jar respectively by default. Running jar alone does not run test. Use `build --dry-run` to preview the task order.

![build has two branches: check depends on test, and assemble depends on jar.](Resources/diagrams/gradle-build-tasks.svg)

An arrow points from a task to one it requires. Request jar to package the library, or build to include the tests as well.

| Goal | Maven | Arguments to the Gradle Wrapper |
| --- | --- | --- |
| Run tests | mvn test | test |
| Test and package this library | mvn package | build |
| Inspect dependencies available to tests | mvn dependency:tree -Dscope=test | dependencies --configuration testRuntimeClasspath |
| Remove project build output | mvn clean | clean |

## Diagnose dependency and toolchain issues :id=h-92797df7369d

implementation supplies dependencies for compiling and running main code. compileOnly supplies its compile classpath, and runtimeOnly supplies the runtime. testImplementation and testRuntimeOnly serve the test source set. When publishing a library, the java-library plugin also provides api for types consumers need on their compile classpath.

~~~powershell
.\gradlew.bat tasks
.\gradlew.bat javaToolchains
.\gradlew.bat dependencies --configuration testRuntimeClasspath
.\gradlew.bat dependencyInsight --dependency junit-jupiter-api --configuration testRuntimeClasspath
~~~

If a class is missing in a test, identify the affected classpath. The last two commands show the full dependency tree and then the paths, selected version and selection reasons for one module. Here the BOM constrains Jupiter’s version. If toolchain 17 is missing, inspect javaToolchains, the JDK installation path and JAVA_HOME. For NO-SOURCE, check the source directories and file extensions. [Java plugin](https://docs.gradle.org/9.9.4/userguide/java_plugin.html) · [Dependency diagnostics](https://docs.gradle.org/9.9.4/userguide/viewing_debugging_dependencies.html)
