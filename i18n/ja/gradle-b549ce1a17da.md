# Gradle 基礎：Wrapper で Java プロジェクトをビルドしてテストする :id=h-8a9ddb7d35f9

gradlew があるプロジェクトで、使う JDK、実行されたテスト、生成された JAR をどう確認するのでしょうか。空のディレクトリからタスクのタイトルを検証する小さな Java ライブラリを作ります。JDK 17、Gradle 9.9.4、Kotlin DSL、JUnit Jupiter を使います。タスク管理サンプルは Maven を使うので、独立して学習できます。

関連ノート：[Maven 基礎](Maven基础.md) · [現代の Java 開発](现代Java开发.md) · [JUnit によるテスト](Junit单元测试&反射&注解.md)

## ビルドツール、スクリプト、JDK を区別する :id=h-96a8cbc3c1ac

Gradle はタスク間の依存関係に従ってコンパイル、テスト、パッケージ作成を実行します。プラグインがタスクと規約を追加します。既存プロジェクトでは同梱の Wrapper を使います。gradle/wrapper/gradle-wrapper.properties で指定された Gradle 配布物を取得し、Windows では `gradlew.bat`、macOS と Linux では `./gradlew` で起動します。

Wrapper を新規生成するには JDK 17 一式と Gradle 9.9.4 をインストールします。JAVA_HOME に JDK のルートを設定し、JDK と Gradle の bin を Path に追加します。新しい PowerShell でコンパイラが見つかり、Gradle が 9.9.4 と表示されることを確かめます。Gradle 自体を動かす JVM とコンパイル・テスト用のツールチェーンは別々に指定できます。この例では両方とも 17 です。[インストール手順](https://docs.gradle.org/9.9.4/userguide/installation.html) · [Java の互換性](https://docs.gradle.org/9.9.4/userguide/compatibility.html)

~~~powershell
java -version
javac -version
gradle --version
~~~

## 空のディレクトリに四つのファイルを作る :id=h-93608479dba9

練習用に gradle-titles ディレクトリを作り、以下の四つのファイルを指定の相対パスに UTF-8 で保存します。settings.gradle.kts でビルドのルートとプロジェクト名が決まります。複数プロジェクト構成では、ここで include を使ってサブプロジェクトを登録します。

**settings.gradle.kts**

~~~kotlin
rootProject.name = "task-titles"
~~~

**build.gradle.kts** に Java プラグイン、依存リポジトリ、ツールチェーン、テストタスクを設定します。ビルドスクリプトは Kotlin DSL、実装は src/main/java の Java コードです。JUnit BOM でライブラリのバージョンを揃え、useJUnitPlatform() でテスト基盤を選びます。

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

## Wrapper を固定し、ビルド結果を確認する :id=h-d6adf2da3743

gradle-titles のルートで実行します。最初のコマンドは起動スクリプトと Wrapper 設定を生成し、公式バイナリ配布物の SHA-256 を固定します。これは新規プロジェクトで一度だけ行います。既存の Wrapper がある場合は二つ目のコマンドから始め、そのプロジェクトが固定したバージョンを使います。初回ビルドには Gradle 配布サーバーと Maven Central への接続が必要です。[Wrapper の手引き](https://docs.gradle.org/9.9.4/userguide/gradle_wrapper.html) · [リリースのチェックサム](https://gradle.org/release-checksums/)

~~~powershell
gradle wrapper --gradle-version 9.9.4 --distribution-type bin --gradle-distribution-sha256-sum b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
.\gradlew.bat --version
.\gradlew.bat build
jar tf build/libs/task-titles-1.0.0.jar
~~~

BUILD SUCCESSFUL と表示されたら build/reports/tests/test/index.html を開き、2 件のテスト成功を確認します。JAR 内には notes/TaskTitle.class があり、テストクラスと JUnit はテスト用クラスパスに置かれます。gradlew、gradlew.bat、gradle/wrapper 内の JAR と properties をコミットします。build と .gradle はローカルの生成物です。

最初のテストの期待値を Read! に変えて再度 build し、失敗レポートの期待値と実際の値を比較します。元に戻してビルドします。入出力が変わらない場合、次のビルドでは一部のタスクに UP-TO-DATE と表示されます。

## Maven での操作に対応する Gradle タスクを見つける :id=h-4fd2ed9435d4

Maven の package はそれ以前のライフサイクルのフェーズを順に通ります。Gradle はタスクグラフに従います。Java プラグインの build は check と assemble に依存し、既定ではそれぞれ test と jar が含まれます。jar 単体では test は実行されません。`build --dry-run` でタスクの順序を確認できます。

![build の依存関係は二つに分かれ、check が test、assemble が jar に依存する。](Resources/diagrams/gradle-build-tasks.svg)

矢印は各タスクから必要なタスクを指します。ライブラリを作るには jar、テストまで実行するには build を指定します。

| 目的 | Maven | Gradle Wrapper の引数 |
| --- | --- | --- |
| テストを実行 | mvn test | test |
| このライブラリをテストしてパッケージ化 | mvn package | build |
| テストで使用する依存関係を表示 | mvn dependency:tree -Dscope=test | dependencies --configuration testRuntimeClasspath |
| ビルドの出力を削除 | mvn clean | clean |

## 依存関係とツールチェーンを調べる :id=h-92797df7369d

implementation は本体のコンパイルと実行、compileOnly は本体のコンパイル時のみ、runtimeOnly は実行時の依存関係を宣言します。テスト用は testImplementation と testRuntimeOnly です。ライブラリ公開時には java-library プラグインの api で、利用側のコンパイルに必要な型の依存関係を公開できます。

~~~powershell
.\gradlew.bat tasks
.\gradlew.bat javaToolchains
.\gradlew.bat dependencies --configuration testRuntimeClasspath
.\gradlew.bat dependencyInsight --dependency junit-jupiter-api --configuration testRuntimeClasspath
~~~

テストでクラスが見つからない場合は、どのクラスパスに載るべきかを確認します。最後の二つのコマンドで依存関係ツリー全体と、特定モジュールの経路・採用バージョン・選択理由を確認できます。この例では BOM による Jupiter のバージョン制約が見えます。17 のツールチェーンが見つからない場合は javaToolchains の検出結果、JDK のパス、JAVA_HOME を確認します。NO-SOURCE と表示されたらソースディレクトリと拡張子を調べます。[Java プラグイン](https://docs.gradle.org/9.9.4/userguide/java_plugin.html) · [依存関係の診断](https://docs.gradle.org/9.9.4/userguide/viewing_debugging_dependencies.html)
