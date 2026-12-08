# Android Testing — Tutorial para crear aplicaciones Android desde VS Code

## Objetivo

Este proyecto funciona como una guía práctica para crear aplicaciones Android nativas utilizando **Visual Studio Code, Java, XML y Gradle**, sin utilizar Android Studio como entorno de desarrollo.

La idea es poder crear desde cero el esqueleto de una aplicación Android mínima, compilarla y generar un APK instalable.

El proyecto está pensado para mantener compatibilidad con dispositivos antiguos, especialmente aquellos que utilizan **Android 4.0.4 (API 15)**.

### Características del proyecto

| Característica | Configuración |
|---|---|
| Editor | Visual Studio Code |
| Lenguaje | Java |
| Interfaz | XML |
| Sistema de compilación | Gradle |
| Gradle Wrapper | 8.13 |
| Android Gradle Plugin | 8.13.2 |
| Java / JDK | 21 |
| Compile SDK | 36 |
| Minimum SDK | 15 |
| Target SDK | 15 |
| Package / Application ID | org.enzorojas.testing |

**Importante:** Android 4.0.4 corresponde a API 15. `minSdk 15` permite declarar esa versión como la mínima compatible, aunque cada aplicación debe evitar utilizar funciones que no existan en esa versión.

---

# PARTE 1 — Preparar el entorno de desarrollo

## 1. Instalar Visual Studio Code

Descargar e instalar Visual Studio Code:

https://code.visualstudio.com/

VS Code será nuestro editor principal para escribir código Java, XML y archivos Gradle.

## 2. Instalar Android Studio

Aunque no utilizaremos Android Studio como editor, lo instalaremos para disponer de sus herramientas oficiales:

- Android SDK.
- Android SDK Build-Tools.
- Android SDK Command-line Tools.
- Java JDK incluido (JBR).

Descargar:

https://developer.android.com/studio

No es necesario utilizar Android Studio para escribir o editar nuestras aplicaciones.

## 3. Configurar Java

En esta instalación utilizamos el JDK incluido con Android Studio:

`C:\Program Files\Android\Android Studio\jbr`

Configurar las variables de entorno de Windows:

```powershell
JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
```

Comprobar:

```powershell
java -version
javac -version
```

Ambos comandos deben funcionar desde una terminal nueva.

## 4. Configurar Android SDK

En esta instalación, el SDK se encuentra en:

`C:\Users\monom\AppData\Local\Android\Sdk`

Configurar la variable de entorno:

```powershell
ANDROID_HOME=C:\Users\monom\AppData\Local\Android\Sdk
```

Comprobar que exista la carpeta:

```powershell
Get-ChildItem "$env:ANDROID_HOME"
```

Es importante disponer de:

- Android SDK Platform.
- Android SDK Build-Tools.
- Android SDK Command-line Tools.

Para este proyecto utilizamos Android SDK Platform 36 y Build-Tools 36.0.0.

## 5. Extensiones recomendadas para VS Code

Instalar estas extensiones:

- Extension Pack for Java.
- Gradle for Java.
- XML (Red Hat).

Estas extensiones facilitan la edición de Java, XML y Gradle.

La compilación Android se realiza mediante Gradle Wrapper desde la terminal integrada de VS Code.

## 6. Crear la carpeta del proyecto

Crear una carpeta para el proyecto:

```powershell
New-Item -ItemType Directory -Force `
    -Path "C:\enzo\proyectos\android_testing"
```

Abrir esa carpeta desde VS Code.

Todos los comandos siguientes deben ejecutarse desde la carpeta raíz del proyecto.

## 7. Configurar Gradle Wrapper

No necesitamos instalar Gradle globalmente.

Utilizaremos Gradle 8.13 mediante Gradle Wrapper.

Para generar el Wrapper, descargar Gradle temporalmente:

```powershell
$Temp = "$env:TEMP\GradleSetup"

New-Item -ItemType Directory -Force -Path $Temp | Out-Null

Invoke-WebRequest `
    "https://services.gradle.org/distributions/gradle-8.13-bin.zip" `
    -OutFile "$Temp\gradle-8.13-bin.zip"

Expand-Archive `
    "$Temp\gradle-8.13-bin.zip" `
    -DestinationPath $Temp -Force

$Gradle = "$Temp\gradle-8.13\bin\gradle.bat"

& $Gradle wrapper --gradle-version 8.13 --distribution-type bin
```

Esto genera los archivos necesarios para ejecutar Gradle desde el propio proyecto.

Comprobar:

```powershell
.\gradlew.bat --version
```

Debe aparecer Gradle 8.13 y la versión de Java utilizada.

A partir de ahora, siempre utilizaremos `gradlew.bat` para compilar.

---

# PARTE 2 — Crear el esqueleto de una aplicación Android

## 1. Crear la estructura de carpetas

Desde la terminal PowerShell:

```powershell
$folders = @(
    "app\src\main\java\org\enzorojas\testing",
    "app\src\main\res\layout",
    "app\src\main\res\values",
    "gradle\wrapper"
)

foreach ($folder in $folders) {
    New-Item -ItemType Directory -Force -Path $folder | Out-Null
}
```

La estructura final será:

```text
android_testing/
│
├── app/
│   ├── build.gradle
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           │
│           ├── java/
│           │   └── org/
│           │       └── enzorojas/
│           │           └── testing/
│           │               └── MainActivity.java
│           │
│           └── res/
│               ├── layout/
│               │   └── activity_main.xml
│               │
│               └── values/
│                   └── strings.xml
│
├── gradle/
│   └── wrapper/
│
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## 2. Crear settings.gradle

Este archivo define el nombre del proyecto y los módulos que lo componen.

```gradle
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = 'AndroidTesting'
include ':app'
```

## 3. Crear build.gradle (raíz)

Define la versión del Android Gradle Plugin.

```gradle
plugins {
    id 'com.android.application' version '8.13.2' apply false
}
```

## 4. Crear gradle.properties

Configuración general de Gradle:

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
```

## 5. Crear app/build.gradle

Este archivo contiene la configuración específica de nuestra aplicación.

```gradle
plugins {
    id 'com.android.application'
}

android {
    namespace 'org.enzorojas.testing'
    compileSdk 36

    defaultConfig {
        applicationId 'org.enzorojas.testing'
        minSdk 15
        targetSdk 15
        versionCode 1
        versionName '1.0'
    }
}
```

Conceptos importantes:

- `namespace`: espacio de nombres utilizado por Android para generar las clases de recursos.
- `applicationId`: identificador único de la aplicación.
- `compileSdk`: versión del SDK utilizada para compilar.
- `minSdk`: versión mínima de Android compatible.
- `targetSdk`: versión de Android para la cual se declara que está preparada la aplicación.
- `versionCode`: número interno de versión.
- `versionName`: versión visible de la aplicación.

**Atención:** `compileSdk 36` no significa que la aplicación requiera Android 16. La compatibilidad mínima se determina mediante `minSdk` y las API utilizadas por el código.

## 6. Crear AndroidManifest.xml

Ubicación:

`app/src/main/AndroidManifest.xml`

Este archivo declara la aplicación y su pantalla principal.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@android:style/Theme.Holo.Light">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>
    </application>
</manifest>
```

La Activity declarada como `MAIN` y `LAUNCHER` será la pantalla que Android abrirá al iniciar la aplicación.

## 7. Crear MainActivity.java

Ubicación:

`app/src/main/java/org/enzorojas/testing/MainActivity.java`

```java
package org.enzorojas.testing;

import android.app.Activity;
import android.os.Bundle;

public class MainActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
}
```

Esta es nuestra Activity principal.

Su función es cargar el diseño XML mediante:

```java
setContentView(R.layout.activity_main);
```

## 8. Crear activity_main.xml

Ubicación:

`app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/welcome_message"
        android:textSize="24sp"
        android:gravity="center" />

</LinearLayout>
```

Este XML define la interfaz visual de nuestra aplicación.

En este caso contiene un `LinearLayout` y un `TextView`.

## 9. Crear strings.xml

Ubicación:

`app/src/main/res/values/strings.xml`

```xml
<resources>
    <string name="app_name">Android Testing</string>
    <string name="welcome_message">¡Hola Android!</string>
</resources>
```

Aquí guardamos los textos de la aplicación para no tener que escribirlos directamente en los archivos Java o XML de interfaz.

---

# PARTE 3 — Compilar y generar el APK

## 1. Compilar

Desde la carpeta raíz del proyecto:

```powershell
.\gradlew.bat assembleDebug
```

Gradle compilará el código Java, procesará los recursos XML y generará el APK.

Si todo funciona correctamente, veremos:

```text
BUILD SUCCESSFUL
```

## 2. Ubicación del APK

El archivo generado estará en:

```text
app\build\outputs\apk\debug\app-debug.apk
```

Este APK puede copiarse al teléfono e instalarse manualmente.

## 3. Volver a compilar después de modificar el código

Cada vez que hagamos cambios en Java, XML o los recursos, ejecutar:

```powershell
.\gradlew.bat assembleDebug
```

El APK se actualizará en la misma ubicación.

## 4. Comandos útiles

Consultar la versión de Gradle:

```powershell
.\gradlew.bat --version
```

Limpiar compilaciones anteriores:

```powershell
.\gradlew.bat clean
```

Limpiar y volver a compilar:

```powershell
.\gradlew.bat clean assembleDebug
```

---

# Notas importantes para futuras aplicaciones

1. Mantener `minSdk 15` si queremos conservar compatibilidad con Android 4.0.4.
2. Verificar que las funciones utilizadas existan en API 15 o implementar alternativas para versiones antiguas.
3. No confundir `compileSdk` con `minSdk`.
4. No eliminar los archivos de Gradle Wrapper: permiten compilar con la versión correcta de Gradle.
5. No subir al repositorio Git las carpetas temporales de compilación ni los archivos locales de configuración.

## Resultado

Con esta estructura tenemos una aplicación Android mínima, desarrollada con Java y XML, que puede compilarse desde Visual Studio Code y generar un APK para instalar manualmente en un dispositivo compatible.

**Este es el punto de partida para construir aplicaciones Android nativas sin depender de Android Studio como editor.**