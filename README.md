# PatientInfoEditWindow

Учебное WPF-окно «Данные о пациенте» (`PatientConsole`): форма ввода с валидацией обязательных полей.

Поля: койка, ФИО, пол, вес, рост, дата рождения (с авторасчётом возраста), группа крови, Rh и др. Ошибки подсвечиваются красной рамкой; при успешной проверке — сообщение «Все ОК!».

## Стек

- .NET 7 (`net7.0-windows`)
- WPF (+ `WindowsFormsHost` для даты)
- LanguageExt.Core

## Запуск

Только Windows:

```bash
dotnet run --project PatientConsole.csproj
```

или откройте `PatientConsole_1_0.sln` в Visual Studio.
