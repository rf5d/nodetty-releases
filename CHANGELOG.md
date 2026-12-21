# Nodetty — Changelog / Список изменений

<!-- Файл создан из changelog.json командой npm run changelog — правьте источник. -->

**English** · [Русский](#русский)

## English

### December 2026

**1.5.3**

- Fixed: a command with endless or very large output could take gigabytes of memory while ⌃C did nothing. Memory no longer grows, and ⌃C stops it at once.
- Security: when connecting through a jump host (ProxyJump), the saved password of the target server is no longer sent to it. You type the jump host's password in the terminal.
- Security: edits made in the app keep the config file's permissions; an unused password grant expires after 2 minutes.
- Command confirmation now also asks when pasting several lines if the terminal would run them right away.
- Fixed: the last edit to a note was lost if you switched tabs (⌘1…⌘9) or closed the tab (⌘W) right away.
- Fixed: if the config file is a symlink (for example, into dotfiles), the first edit replaced it with a regular file.
- Fixed: auto-reconnect didn't work if “Permission denied” was in the output before the drop; clicking “Reconnect” several times left extra connections behind.
- A slow disk, iCloud or the Keychain no longer freezes the window.
- New shortcuts: ⌃Tab and ⌃⇧Tab for the next and previous tab. ⇧⌘] and ⇧⌘[ still work.

**1.5.2**

- Updated the app foundation (Tauri 2.13) and supporting libraries: bug fixes, and no known vulnerable or abandoned libraries left in the dependencies.
- Every release now passes all checks automatically before it ships, so a broken version won't reach you.

**1.5.1**

- Fixed: after starting with several restored tabs, Nodetty could use almost 1 GB of memory.
- GPU acceleration is now a separate setting (⚙ → Terminal), off by default: without it the terminal uses less memory and is just as fast.
- Tabs can be renamed: double-click a tab or choose Rename… in its menu. The name survives a restart and is gone once you close the tab.

**1.5.0**

- The app is about a quarter smaller — and just as fast.
- The terminal runs on the new xterm.js: output without flicker, and visible tabs are drawn by the GPU, so heavy output is faster.
- New setting “Scrollback” (⚙ → Terminal). The default is 5,000 lines instead of 10,000, so terminals use about half the memory.
- Less background work: the config isn't re-read while the window is minimized, and an unchanged file isn't parsed again.

**1.4.1**

- Security: a saved server password is handed only to the ssh launched by Nodetty itself — once per connection. Before, another program on the Mac could get it bypassing the Keychain.
- Security: a host or user starting with “-” or containing spaces can no longer be saved or launched — ssh would treat it as its own option.
- Fixed: “Detect country and provider for all” stopped halfway through the list.
- Fixed: the last edits to a note were lost if you quit right away. Now the note is saved first.
- Fixed: a stuck tab could block typing in all the others.
- Updated the serde_json library (vulnerability fixes) and removed leftover “zombie” processes after opening links and the config.

**1.4.0**

- Tabs can be dragged with the mouse to reorder them.
- The active tab stands out more: lighter background and a gold underline.
- Tab menu on right-click: reconnect, duplicate, reveal the server in the tree, close others or close to the right.
- ⇧⌘T brings back a closed tab — with the same split panes, reconnected.
- Double-click empty space in the tab bar to open a new local terminal.
- With connections open, ⌘Q and closing the window ask first. Turn it off in the Terminal settings.
- Fixed: the Delete item in context menus looked like an empty red bar.

### November 2026

**1.3.0**

- Import servers from ~/.ssh/config: on first launch or any time from the Terminal menu, choosing which ones.
- Variables in cheat sheets: {{service}} asks for a value before running, {{service:nginx}} comes with a default. Entered values are remembered per server.
- Command confirmation: mark a folder or server, and commands from cheat sheets or notes run only after you confirm.
- Tabs and panes are restored after a restart.
- A dot next to each server shows whether it responds: green — yes, red — no.
- A «Cheat sheets:» label in front of the cheat sheet buttons.

**1.2.0**

- Search the terminal output: ⌘F, jump between matches with ⌘G and ⇧⌘G, case-sensitive and regex modes.
- Nodetty now tells you when a new version is out. Turn the check off or run it manually in About.
- Notes are parsed by a well-tested library: they look the same, and quotes, dividers and strikethrough now work too.

**1.1.0**

- Changelog — now on the website and in About → What's new.
- If input didn't reach the terminal or macOS denied Keychain access, the app now tells you instead of staying silent.
- Fixed a memory leak when opening and closing panes a lot.
- The app window is now protected against foreign code (Content Security Policy).
- Major internal code restructuring — behavior is the same, new features will be easier to add.

**1.0.3**

- User guide in English and Russian: install, sync, keys, tmux, shortcuts.

**1.0.1**

- Internal improvements: automated tests and developer documentation.

**1.0.0**

- ShellDeck is now Nodetty. Your config and saved passwords move over automatically.
- ⌘C copies the terminal selection; right-click no longer clears it.
- ⌥ + drag selects text over tmux, mc and vim.
- Copying in tmux on a server goes straight to your Mac clipboard.
- About window and a way to support the project.
- Ready-made builds for Apple Silicon and Intel on GitHub.

**0.9**

- Split panes: up to four terminals per tab, typing into all panes at once.
- Own app menu: ⌘W closes a pane, not the window.
- Server stats: OS, uptime, load, memory, disk.
- Markdown notes for servers and folders, with a Run button on code blocks.

**0.8**

- Server passwords live in the macOS Keychain and are filled in automatically.
- Install your SSH key on a server in one click, RouterOS included.
- Auto-reconnect on dropped connections and a Command on connect (e.g. tmux).
- Tab colors for folders and servers — so you don't mix up production.
- tmux and mc now open full-size right away.

**0.7**

- Your own list of systems (Linux, FreeBSD, RouterOS…) with label colors.
- Hoster suggestions while typing.
- Better contrast, folder icons, adjustable interface and terminal font size.

**0.6**

- Folders right in the tree: create, rename, delete, drag.

**0.5**

- Drag servers to reorder them or move them between folders.

**0.4**

- Server info: user, IP, country flag, hoster.

**0.3**

- Cheat sheets are editable right in the app.

**0.2**

- Add and edit servers with a form, not only in the file.

**0.1**

- First version: server tree, terminal tabs, cheat sheets, config in iCloud.

## Русский

### Декабрь 2026

**1.5.3**

- Исправлено: команда с бесконечным или очень большим выводом могла занять гигабайты памяти, а ⌃C — не срабатывать. Теперь память не растёт, а ⌃C останавливает её сразу.
- Безопасность: при входе через промежуточный сервер (ProxyJump) ему больше не отправляется сохранённый пароль конечного сервера. Пароль промежуточного сервера введёте в терминале.
- Безопасность: правка из приложения сохраняет права доступа к файлу конфига; неиспользованный доступ к паролю сгорает через 2 минуты.
- Подтверждение команд: спрашиваем и при вставке нескольких строк, если терминал выполнил бы их сразу.
- Исправлено: последняя правка заметки терялась, если сразу перейти на другую вкладку (⌘1…⌘9) или закрыть её (⌘W).
- Исправлено: если файл конфига — ссылка (например, на dotfiles), первая правка заменяла её обычным файлом.
- Исправлено: переподключение не срабатывало, если перед обрывом в выводе было «Permission denied»; «Переподключить» несколько раз подряд оставляло лишние подключения.
- Медленный диск, iCloud или Связка ключей больше не подвешивают окно.
- Новые клавиши: ⌃Tab и ⌃⇧Tab — следующая и предыдущая вкладка. Прежние ⇧⌘] и ⇧⌘[ работают.

**1.5.2**

- Обновлены основа приложения (Tauri 2.13) и вспомогательные библиотеки: исправления ошибок, в зависимостях не осталось ни одной известной уязвимости или заброшенной библиотеки.
- Перед каждым выпуском теперь автоматически проходят все проверки — версия с ошибкой до вас не дойдёт.

**1.5.1**

- Исправлено: после запуска с несколькими восстановленными вкладками Nodetty мог занимать почти 1 ГБ памяти.
- Ускорение видеокартой теперь отдельная настройка (⚙ → «Терминал»), по умолчанию выключена: без него терминал занимает меньше памяти, а работает так же быстро.
- Вкладку можно переименовать: двойной клик по ней или «Переименовать…» в её меню. Имя сохраняется и после перезапуска, а при закрытии вкладки пропадает.

**1.5.0**

- Приложение стало примерно на четверть меньше — при той же скорости работы.
- Терминал на новой версии xterm.js: вывод без мерцания, а видимые вкладки рисует видеокарта — большой вывод идёт быстрее.
- Новая настройка «История прокрутки» (⚙ → «Терминал»). По умолчанию 5 000 строк вместо 10 000 — терминалы занимают примерно вдвое меньше памяти.
- Меньше работы в фоне: пока окно свёрнуто, конфиг не перечитывается, а неизменённый файл не разбирается заново.

**1.4.1**

- Безопасность: сохранённый пароль сервера получает только ssh, запущенный самим Nodetty, — один раз на подключение. Раньше другая программа на маке могла получить его в обход Связки ключей.
- Безопасность: хост или пользователь, начинающиеся с «-» или с пробелами, больше не сохраняются и не запускаются — ssh принял бы их за свои параметры.
- Исправлено: «Определить страну и хостера для всех» обрывалось на середине списка.
- Исправлено: последние правки заметки терялись, если сразу закрыть приложение. Теперь заметка сначала сохраняется.
- Исправлено: зависшая вкладка могла блокировать ввод во все остальные.
- Обновлена библиотека serde_json (исправлены уязвимости) и убраны «зомби»-процессы после открытия ссылок и конфига.

**1.4.0**

- Вкладки можно перетаскивать мышью, меняя их порядок.
- Активная вкладка стала заметнее: светлый фон и золотая черта снизу.
- Меню вкладки по правому клику: переподключить, дублировать, показать сервер в дереве, закрыть другие или справа.
- ⇧⌘T возвращает закрытую вкладку — с тем же разделением и переподключением.
- Двойной клик по пустому месту строки вкладок открывает новый локальный терминал.
- Если открыты подключения, ⌘Q и закрытие окна сначала спросят. Отключить — в настройках «Терминал».
- Исправлено: пункт «Удалить» в контекстном меню выглядел пустой красной полосой.

### Ноябрь 2026

**1.3.0**

- Импорт серверов из ~/.ssh/config: при первом запуске или в любой момент из меню «Терминал», с выбором, какие именно.
- Переменные в шпаргалках: {{сервис}} спросит значение перед запуском, {{сервис:nginx}} — со значением по умолчанию. Введённое запоминается для каждого сервера.
- Подтверждение команд: отметьте папку или сервер — и команда из шпаргалки или заметки выполнится только после «Да».
- Вкладки и панели восстанавливаются после перезапуска.
- Точка у сервера в дереве показывает, отвечает ли он: зелёная — да, красная — нет.
- Подпись «Шпаргалки:» перед кнопками шпаргалок.

**1.2.0**

- Поиск по выводу терминала: ⌘F, переход по совпадениям — ⌘G и ⇧⌘G, учёт регистра и регулярные выражения.
- Nodetty сам сообщит о новой версии. Проверку можно выключить или запустить вручную в «О программе».
- Заметки разбирает проверенная библиотека: выглядят как раньше, а цитаты, разделители и зачёркивание теперь тоже работают.

**1.1.0**

- Список изменений — теперь на сайте и в «О программе → Что нового».
- Если ввод не дошёл до терминала или macOS не дала доступ к Связке ключей, приложение теперь скажет об этом, а не промолчит.
- Исправлена утечка памяти при частом открытии и закрытии панелей.
- Защита окна приложения от постороннего кода (Content Security Policy).
- Большая внутренняя переработка кода — поведение не изменилось, а новые функции станет проще добавлять.

**1.0.3**

- Руководство пользователя на русском и английском: установка, синхронизация, ключи, tmux, горячие клавиши.

**1.0.1**

- Внутренние улучшения: автоматические тесты и документация для разработки.

**1.0.0**

- ShellDeck теперь называется Nodetty. Конфиг и сохранённые пароли переносятся сами.
- ⌘C копирует выделение в терминале; правый клик больше не сбрасывает выделение.
- ⌥ + мышь выделяет текст поверх tmux, mc и vim.
- Копирование в tmux на сервере сразу попадает в буфер обмена мака.
- «О программе» и возможность поддержать проект.
- Готовые сборки для Apple Silicon и Intel — на GitHub.

**0.9**

- Разделение экрана: до четырёх терминалов во вкладке, ввод сразу во все панели.
- Собственное меню приложения: ⌘W закрывает панель, а не окно.
- Сводка о сервере: ОС, аптайм, нагрузка, память, диск.
- Заметки к серверам и папкам в Markdown, с кнопкой «Выполнить» у блоков кода.

**0.8**

- Пароли серверов хранятся в Связке ключей macOS и подставляются сами.
- Установка вашего SSH-ключа на сервер в один клик, включая RouterOS.
- Автопереподключение при обрыве связи и «Команда при входе» (например, tmux).
- Цвет вкладок для папок и серверов — чтобы не перепутать продакшн.
- tmux и mc сразу открываются на весь экран.

**0.7**

- Свой список систем (Linux, FreeBSD, RouterOS…) с цветами меток.
- Подсказки хостеров при вводе.
- Выше контраст, иконки папок, настраиваемый размер интерфейса и шрифта терминала.

**0.6**

- Папки прямо в дереве: создание, переименование, удаление, перетаскивание.

**0.5**

- Серверы можно перетаскивать, меняя порядок и папку.

**0.4**

- Справка о сервере: пользователь, IP, страна с флагом, хостер.

**0.3**

- Шпаргалки редактируются прямо в приложении.

**0.2**

- Серверы добавляются и правятся через форму, а не только в файле.

**0.1**

- Первая версия: дерево серверов, вкладки с терминалом, шпаргалки, конфиг в iCloud.
