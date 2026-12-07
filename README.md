<p align="center">
  <img src="docs/images/banner-ru.png" alt="Shibuya Library — библиотека ТП-паков для Uni" width="100%">
</p>

<p align="center"><a href="README.en.md">English</a> · <b>Русский</b></p>

<p align="center">
  <a href="https://github.com/shibuyakyo/shibuya-library-app/releases/latest"><img src="https://img.shields.io/github/v/release/shibuyakyo/shibuya-library-app?label=release&color=8c40dd" alt="Последняя версия"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0b6bcb" alt="Windows 10 | 11">
  <a href="https://discord.gg/xD5GGjC57c"><img src="https://img.shields.io/badge/Discord-community-5865f2?logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <b>Shibuya Library</b> — библиотека ТП-паков для Uni. Соберите паки от любых авторов в одном месте,<br>
  найдите нужный маршрут за секунды и поставьте его в Uni одним нажатием.
</p>

<p align="center">
  <a href="https://github.com/shibuyakyo/shibuya-library-app/releases/latest"><b>⬇ Скачать для Windows</b></a><br>
  <sub>Windows 10 и 11</sub>
</p>

## Что умеет

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/ru-pack.png" alt="Экран пака">
      <h3>Все паки в одном месте</h3>
      Добавьте ZIP или папку от любого автора — кнопкой или просто перетащите в окно. Названия папок и маршрутов остаются как у автора, какой бы глубокой ни была вложенность.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/ru-icons.png" alt="Выбор значка маршрута">
      <h3>Значки маршрутов</h3>
      Сундуки, окулы, феи, испытания на время, загадки, усыпальницы — значок ставится сам по названию папки. Не угадал — щёлкните по значку и выберите другой.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/ru-search.png" alt="Поиск по всем пакам">
      <h3>Поиск и избранное</h3>
      Ищет по всем пакам сразу, даже глубоко во вложенных папках. Любимые маршруты — в «Избранное» одной звёздочкой.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/ru-region.png" alt="Экран региона">
      <h3>Регионы</h3>
      Маршруты всех паков по регионам игры — от Мондштадта до Нод-Края и Снежной.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/ru-panel.png" alt="Панель маршрута">
      <h3>Use — и маршрут в Uni</h3>
      Маршрут ложится в Uni как <code>waypoints.json</code>. Прежний файл сохраняется — передумали, нажмите <b>«Отменить»</b>. Внизу всегда видно, что сейчас стоит в Uni.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/ru-theme.png" alt="Настройка оформления">
      <h3>Оформление под себя</h3>
      11 тем, светлая и тёмная, свой цвет и символ для каждого пака, частицы регионов и своя фоновая картинка.
    </td>
  </tr>
</table>

## Как установить

1. Скачайте `ShibuyaLibrary-Setup-<версия>.exe` в разделе [Releases](https://github.com/shibuyakyo/shibuya-library-app/releases/latest).
2. Запустите. Если Windows покажет окно «Система Windows защитила ваш компьютер», нажмите **Подробнее** (1) → **Выполнить в любом случае** (2). Окно появляется потому, что у установщика нет платной цифровой подписи.
3. Лаунчер сам найдёт папку Uni (обычно `C:\uni`). Если не нашёл — выберите её кнопкой с папкой вверху окна.

<p align="center">
  <img src="docs/images/smartscreen.png" alt="Windows SmartScreen: «Подробнее», затем «Выполнить в любом случае»" width="720">
</p>

## Как пользоваться

1. **Добавьте пак** — ZIP или папку.
2. **Откройте пак** и выберите маршрут.
3. **Нажмите Use** — маршрут уже в Uni.

## Обновления

При запуске лаунчер сам проверяет, вышла ли новая версия, скачивает её и предлагает перезапуститься. Ничего искать и скачивать вручную не нужно.

## Вопросы

<details>
<summary><b>Меняет ли лаунчер файлы паков?</b></summary>
<br>
Нет. Паки копируются в папку лаунчера, ваши исходные файлы остаются как есть.
</details>

<details>
<summary><b>Где хранятся паки?</b></summary>
<br>
В <code>%APPDATA%\Shibuya Library\packs</code>. Библиотеку можно перенести в другую папку или на другой диск в настройках (шестерёнка → <i>Другие настройки</i>).
</details>

<details>
<summary><b>Поставил не тот маршрут — что делать?</b></summary>
<br>
Нажмите <b>«Отменить»</b> сразу после Use или откройте кнопку папки Uni вверху и выберите <i>«Отменить последнюю установку»</i>. Прежний <code>waypoints.json</code> вернётся на место.
</details>

<details>
<summary><b>Где сообщить об ошибке или задать вопрос?</b></summary>
<br>
В нашем <a href="https://discord.gg/xD5GGjC57c">Discord</a>.
</details>

## Лицензия

Все права защищены. Shibuya Library бесплатна для личного использования. Делиться ею можно: ссылкой на эту страницу или неизменённым установщиком — с указанием автора (shibuyakyo) и ссылкой сюда. Нельзя копировать или изменять программу и выдавать её за свою. Подробнее — в [LICENSE](LICENSE).

Свежая версия всегда на странице [Releases](https://github.com/shibuyakyo/shibuya-library-app/releases/latest).

---

<sub>Shibuya Library — фанатский проект, не связан с HoYoverse.</sub>
