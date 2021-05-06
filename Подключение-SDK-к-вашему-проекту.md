Для использования моего SDK в своём проекте вам, для начала, нужно его туда подключить.
Сделать это можно четырьмя описанными ниже способами.
Выбирайте тот, который больше подходит в вашем случае.

# Содержание
* [Использование инструментов сборки](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8)
  * [Добавление зависимости в проект с **Maven**](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-%D1%81-maven)
  * [Добавление зависимости в проект с **Gradle**](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-%D1%81-gradle)
* [Ручное подключение в вашей IDE](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%A0%D1%83%D1%87%D0%BD%D0%BE%D0%B5-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2-%D0%B2%D0%B0%D1%88%D0%B5%D0%B9-ide)
  * [Подключение зависимости в **Eclipse IDE**](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-%D0%B2-eclipse-ide)
  * [Подключение зависимости в **Intellij IDEA**](https://github.com/SoKnight/EasyDonateSDK/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-SDK-%D0%BA-%D0%B2%D0%B0%D1%88%D0%B5%D0%BC%D1%83-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83#%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-%D0%B2-intellij-idea)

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
1. Загрузите JAR-файл с суффиксом `-shaded` из последнего актуального релиза [здесь](https://github.com/SoKnight/EasyDonateSDK/releases).
2. Нажмите **File** в верхнем меню -> **Project Structure...**. [Показать](https://imgur.com/6b282Mq)
3. Перейдите в раздел **Libraries** -> **+** -> **Java**. [Показать](https://imgur.com/fhH13mT)
4. Выберите скачанный файл из п.1 и нажмите **ОК**. [Показать](https://imgur.com/qZgm4y4)
5. В появившемся окне **Choose Modules** также нажмите **ОК**. [Показать](https://imgur.com/rwNDpCc)
6. В окне структуры проекта нажмите **Apply** -> **ОК**. [Показать](https://imgur.com/s7ZBuj7)
7. Убедитесь, что библиотека подключена. [Показать](https://imgur.com/peAYW86)

