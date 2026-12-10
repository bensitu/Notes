# Gradle 基础：用 Wrapper 构建并测试 Java 项目

拿到一个带 gradlew 的项目，怎样确认用哪个 JDK、测试是否真的执行、生成的 JAR 在哪里？下面从空目录构建一个校验任务标题的 Java 库。示例使用 JDK 17、Gradle 9.9.4、Kotlin DSL 和 JUnit Jupiter。任务管理示例本身继续使用 Maven，两种构建方式可以独立练习。

相关笔记：[Maven 基础](Maven基础.md) · [现代 Java 开发](现代Java开发.md) · [JUnit 单元测试](Junit单元测试&反射&注解.md)

## 区分构建工具、脚本和 JDK

Gradle 根据任务之间的依赖关系安排编译、测试和打包。插件为项目添加任务和约定。已有项目优先运行仓库里的 Wrapper，它根据 gradle/wrapper/gradle-wrapper.properties 下载指定的 Gradle 发行包。Windows 用 `gradlew.bat`，macOS 和 Linux 用 `./gradlew`。

本练习从零生成 Wrapper，需要先安装完整 JDK 17 和 Gradle 9.9.4。设置 JAVA_HOME 指向 JDK 根目录，把 JDK 和 Gradle 的 bin 目录加入 Path。在新 PowerShell 中运行下列命令，确认能找到编译器、Gradle 版本为 9.9.4。运行 Gradle 的 JVM 和编译、测试用的 Java 工具链可分别指定，本例都用 17。[安装指南](https://docs.gradle.org/9.9.4/userguide/installation.html) · [Java 兼容性](https://docs.gradle.org/9.9.4/userguide/compatibility.html)

~~~powershell
java -version
javac -version
gradle --version
~~~

## 在空目录创建四个文件

新建一个独立的 gradle-titles 目录，在里面按下面的相对路径保存四个 UTF-8 文件。settings.gradle.kts 标识构建并命名根项目。多模块项目也在这里用 include 注册子项目。

**settings.gradle.kts**

~~~kotlin
rootProject.name = "task-titles"
~~~

**build.gradle.kts** 配置 Java 插件、依赖仓库、工具链和测试任务。Kotlin DSL 用于编写构建脚本，业务代码仍在 src/main/java。JUnit BOM 统一测试库的版本，useJUnitPlatform() 让 test 任务使用 JUnit Platform。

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

## 固定 Wrapper 并验证构建

在 gradle-titles 根目录执行。第一条生成启动脚本和 Wrapper 配置，同时固定官方二进制发行包的 SHA-256。新项目只需引导一次；已有 Wrapper 的项目从第二条开始，用它固定的版本。初次运行需要访问 Gradle 发行服务器和 Maven Central。[Wrapper 指南](https://docs.gradle.org/9.9.4/userguide/gradle_wrapper.html) · [发行包校验值](https://gradle.org/release-checksums/)

~~~powershell
gradle wrapper --gradle-version 9.9.4 --distribution-type bin --gradle-distribution-sha256-sum b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
.\gradlew.bat --version
.\gradlew.bat build
jar tf build/libs/task-titles-1.0.0.jar
~~~

预期输出 BUILD SUCCESSFUL。打开 build/reports/tests/test/index.html，应有两项测试通过。JAR 中应出现 notes/TaskTitle.class；测试类与 JUnit 留在测试类路径上。把 gradlew、gradlew.bat 以及 gradle/wrapper 下的 JAR 和 properties 一起提交，build 和 .gradle 是本地生成目录。

试把第一项测试的期望值改为 Read!，再次 build，查看失败报告里的期望值和实际值。改回后重新 build。输入和输出都未改变时，后续构建中的部分任务可能标为 UP-TO-DATE。

## 从 Maven 命令找到 Gradle 任务

Maven 的 package 会经过此前的生命周期阶段。Gradle 按任务图执行，Java 插件的 build 依赖 check 和 assemble，默认分别带上 test 和 jar。单独执行 jar 时不会带上 test。可以用 `build --dry-run` 先看任务图中的执行顺序。

![build 的两条依赖分支：check 依赖 test，assemble 依赖 jar。](Resources/diagrams/gradle-build-tasks.svg)

箭头从任务指向它需要的任务。只运行 jar 会生成库文件；要同时检查测试结果，可从 build 开始。

| 目的 | Maven | Gradle Wrapper 后的参数 |
| --- | --- | --- |
| 运行测试 | mvn test | test |
| 测试并打包本例的库 | mvn package | build |
| 列出测试运行时依赖 | mvn dependency:tree -Dscope=test | dependencies --configuration testRuntimeClasspath |
| 清除本项目构建输出 | mvn clean | clean |

## 排查依赖与工具链

implementation 提供主代码编译和运行需要的依赖，compileOnly 只进入主代码编译类路径，runtimeOnly 在运行时使用。testImplementation 和 testRuntimeOnly 对应测试。发布库时，java-library 插件还提供 api，用于需要暴露给调用方编译的类型。

~~~powershell
.\gradlew.bat tasks
.\gradlew.bat javaToolchains
.\gradlew.bat dependencies --configuration testRuntimeClasspath
.\gradlew.bat dependencyInsight --dependency junit-jupiter-api --configuration testRuntimeClasspath
~~~

测试找不到类时，先看它在哪个类路径上。最后两条命令分别显示整棵依赖树和指定模块的引入路径、选中版本与原因；本例可看到 BOM 对 Jupiter 版本的约束。如果报告找不到 17 工具链，检查 javaToolchains 的发现结果、JDK 安装路径和 JAVA_HOME。出现 NO-SOURCE 时，检查类所在目录和文件后缀。[Java 插件](https://docs.gradle.org/9.9.4/userguide/java_plugin.html) · [依赖诊断](https://docs.gradle.org/9.9.4/userguide/viewing_debugging_dependencies.html)
