Для использования моего SDK в своём проекте вам, для начала, нужно его туда подключить.
Сделать это можно четырьмя описанными ниже способами.
Выбирайте тот, который больше подходит в вашем случае.

# Содержание
* [Использование инструментов сборки](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Использование-инструментов-сборки)
  * [Добавление зависимости в проект с **Maven**](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Добавление-зависимости-в-проект-с-maven)
  * [Добавление зависимости в проект с **Gradle**](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Добавление-зависимости-в-проект-с-gradle)
* [Ручное подключение в вашей IDE](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Ручное-подключение-в-вашей-ide)
  * [Подключение зависимости в **Eclipse IDE**](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Подключение-зависимости-в-eclipse-ide)
  * [Подключение зависимости в **Intellij IDEA**](https://github.com/SoKnight/EasyDonateSDK/wiki/Подключение-SDK-к-вашему-проекту#Подключение-зависимости-в-intellij-idea)

# Использование инструментов сборки
Наиболее быстрый способ начать использовать SDK - подключить его к проекту как зависимость.
Сделать это вы можете через Maven или Gradle, что вам больше по душе.

## Добавление зависимости в проект с Maven
Сначала необходимо подключить репозиторий JitPack, если он ещё не подключён в вашем проекте:
```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```
Затем добавьте зависимость:
```xml
    <dependencies>
        <dependency>
            <groupId>com.github.SoKnight</groupId>
            <artifactId>EasyDonateSDK</artifactId>
            <version>VERSION</version>
        </dependency>
    </dependencies>
```
**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки: 
[![](https://jitpack.io/v/SoKnight/EasyDonateSDK.svg)](https://jitpack.io/#SoKnight/EasyDonateSDK)

## Добавление зависимости в проект с Gradle
Здесь, как и в случае с Maven, вам нужно иметь подключённый репозиторий JitPack в вашем проекте:
```gradle
    repositories {
        maven { url 'https://jitpack.io' }
    }
```
А также добавьте зависимость:
```gradle
    dependencies {
        implementation 'com.github.SoKnight:EasyDonateSDK:VERSION'
    }
```
**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки: 
[![](https://jitpack.io/v/SoKnight/EasyDonateSDK.svg)](https://jitpack.io/#SoKnight/EasyDonateSDK)

# Ручное подключение в вашей IDE
Если же вы не имеете опыта работы с инструментами сборки выше, или среди них нет вашего, или же по какой-то иной причине вы не можете воспользоваться предложенными выше инструкциями, то вы можете вручную добавить данную библиотеку в ваш проект.

## Подключение зависимости в **Eclipse IDE**
1. Загрузите JAR-файл с суффиксом `-shaded` из последнего актуального релиза [здесь](https://github.com/SoKnight/EasyDonateSDK/releases).
2. Нажмите **ПКМ** по проекту -> **Build Path** -> **Configure Build Path...**. [Показать](https://imgur.com/DpA1xBK)
3. Нажмите **Add External JARs...**, выберите скачанный файл из п.1 и нажмите **Открыть**. [Показать](https://imgur.com/iDBF7ga)
4. Нажмите **Apply and Close**. [Показать](https://imgur.com/cKzrOHB)
5. Убедитесь, что библиотека подключена. [Показать](https://imgur.com/weOKCVS)

## Подключение зависимости в **Intellij IDEA**
(TODO)

