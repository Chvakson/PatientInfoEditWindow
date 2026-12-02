# PatientInfoEditWindow

Учебное WPF-окно «Данные о пациенте» с валидацией обязательных полей.

<!-- ![PatientInfoEditWindow](docs/screenshot.png) -->

> 📷 **Скриншот:** UI-превью в git нет (есть только иконка предупреждения `Warning red.svg`). Запустите приложение на Windows, снимите окно формы и положите в `docs/screenshot.png`.

## Поля формы

Койка, ФИО, пол, вес, рост, дата рождения (возраст считается автоматически), группа крови, Rh и др. Ошибки — красная рамка; при успехе — «Все ОК!».

## Стек

| | |
| --- | --- |
| TFM | `net7.0-windows` |
| UI | WPF (+ `WindowsFormsHost` для даты) |
| Прочее | LanguageExt.Core |

## Запуск

Только Windows:

```bash
dotnet run --project PatientConsole.csproj
```

Или `PatientConsole_1_0.sln` в Visual Studio.
