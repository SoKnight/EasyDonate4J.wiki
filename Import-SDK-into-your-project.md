[mavenReleaseImg]: https://img.shields.io/maven-central/v/ru.easydonate.easydonate4j/parent?label=актуальная%20версия&color=3BAF18&style=for-the-badge
[mavenRelease]: https://search.maven.org/search?q=g:ru.easydonate.easydonate4j

[linkBuildTools]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-using-any-build-tools
[linkWithMaven]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-sdk-with-maven
[linkWithGradle]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-sdk-with-gradle
[linkManual]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-into-your-ide
[linkEclipse]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-sdk-in-eclipse-ide-project
[linkIntellij]: https://github.com/SoKnight/EasyDonate4J/wiki/Import-SDK-into-your-project#import-sdk-in-intellij-idea-project

Для использования нашего SDK в своём проекте вам, для начала, нужно его туда подключить.<br>
Сделать это можно четырьмя описанными ниже способами.<br>
Выбирайте тот, который больше подходит в Вашем случае.

# Содержание
* [Использование инструментов сборки][linkBuildTools]
  * [Добавление зависимости в проект с Maven][linkWithMaven]
  * [Добавление зависимости в проект с Gradle][linkWithGradle]
* [Ручное подключение в Вашей IDE][linkManual]
  * [Подключение библиотеки в Eclipse IDE][linkEclipse]
  * [Подключение библиотеки в Intellij IDEA][linkIntellij]

# Import using any build tools
Наиболее быстрый способ начать использовать SDK - подключить его к проекту как зависимость.<br>
Сделать это Вы можете через Maven или Gradle, что Вам больше по душе.

[![mavenReleaseImg]][mavenRelease]

## Import SDK with Maven
Начиная с версии `2.0.0` все артифакты загружаются в центральный репозиторий Maven.<br>
Поэтому здесь Вам достаточно только добавить зависимость для нужных модулей.

Например, способ подключения модуля для работы с API v3:
```xml
    <dependencies>
        <dependency>
            <groupId>ru.easydonate.easydonate4j</groupId>
            <artifactId>api-v3</artifactId>
            <version>VERSION</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
```
**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки.<br>
Информацию об актуальной версии Вы можете получить, взглянув немного выше.

## Import SDK with Gradle
Здесь, как и в случае с Maven, Вам достаточно просто добавить нужные зависимости.

Например, способ подключения модуля для работы с API v3:
```gradle
    dependencies {
        implementation 'ru.easydonate.easydonate4j:api-v3:VERSION'
    }
```
**ВАЖНО!** Не забудьте заменить `VERSION` на актуальную версию библиотеки.<br>
Информацию об актуальной версии Вы можете получить, взглянув немного выше.

# Import into your IDE
Если же Вы не имеете опыта работы с инструментами сборки выше, или среди них нет Вашего, или же по какой-то иной причине Вы не можете воспользоваться предложенными выше инструкциями, то Вы можете вручную подключить данную библиотеку к Вашему проекту.

## Import SDK in Eclipse IDE project
1. Загрузите JAR-файл с суффиксом `-shaded` из последнего актуального релиза [здесь](https://github.com/SoKnight/EasyDonateSDK/releases).
2. Нажмите **ПКМ** по проекту -> **Build Path** -> **Configure Build Path...**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/eclipse-step-2.png)
3. Нажмите **Add External JARs...**, выберите скачанный файл из п.1 и нажмите **Открыть**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/eclipse-step-3.png)
4. Нажмите **Apply and Close**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/eclipse-step-4.png)
5. Убедитесь, что библиотека подключена. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/eclipse-step-5.png)

## Import SDK in Intellij IDEA project
1. Загрузите JAR-файл с суффиксом `-shaded` из последнего актуального релиза [здесь](https://github.com/SoKnight/EasyDonateSDK/releases).
2. Нажмите **File** в верхнем меню -> **Project Structure...**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-2.png)
3. Перейдите в раздел **Libraries** -> **+** -> **Java**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-3.png)
4. Выберите скачанный файл из п.1 и нажмите **ОК**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-4.png)
5. В появившемся окне **Choose Modules** также нажмите **ОК**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-5.png)
6. В окне структуры проекта нажмите **Apply** -> **ОК**. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-6.png)
7. Убедитесь, что библиотека подключена. [Показать](https://raw.githubusercontent.com/SoKnight/EasyDonateSDK/master/wiki/images/intellij-step-7.png)

