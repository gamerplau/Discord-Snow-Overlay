# Discord-Snow-Overlay
Лёгкий прозрачный оверлей со снегопадом для Windows, привязанный напрямую к окну Discord. Не требует Visual Studio, Windows SDK или сторонних библиотек — собирается встроенным в Windows компилятором .NET Framework.
Простой прозрачный оверлей со снегопадом для **Discord** на Windows. Не перехватывает клики, не мешает другим окнам и собирается без Visual Studio и сторонних библиотек.

## Что умеет

- Идёт только поверх окна Discord (`Discord`, `DiscordPTB`, `DiscordCanary`).
- Не перекрывает другие приложения: если поверх Discord открыто другое окно, снег остаётся только на видимой части Discord.
- Автоматически подстраивается под размер и положение окна, прячется при сворачивании или закрытии Discord.
- Работает в фоне и не появляется в панели задач и `Alt + Tab`.

## Требования

- Windows 10 / 11
- Discord
- `.NET Framework 4.x` (уже встроен в Windows)

## Сборка и запуск

Откройте терминал в папке с `SnowOverlay.cs` и выполните:

```cmd
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /optimize+ /out:snow.exe /r:System.Windows.Forms.dll,System.Drawing.dll SnowOverlay.cs
snow.exe
```

На 32-битной Windows замените `Framework64` на `Framework`.

## Горячие клавиши

- `Ctrl + Alt + S` — пауза / продолжить снег
- `Ctrl + Alt + Q` — закрыть программу

## Лицензия

MIT
