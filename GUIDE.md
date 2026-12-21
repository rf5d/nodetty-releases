# Nodetty — User Guide / Руководство

**English** · [Русский](#русский)

> Nodetty’s interface is in Russian for now. Below, menu items and buttons are given as they appear in the app,
> with an English translation in brackets.

- [Install](#install)
- [First launch](#first-launch)
- [Servers, folders, cheat sheets](#servers-folders-cheat-sheets)
- [Passwords and SSH keys](#passwords-and-ssh-keys)
- [Sync between Macs](#sync-between-macs)
- [Moving to a new Mac](#moving-to-a-new-mac)
- [Upgrading from ShellDeck](#upgrading-from-shelldeck)
- [tmux tips](#tmux-tips)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

## Install

1. Download `Nodetty-X.Y.Z-macos.zip` from [Releases](../../releases/latest). One file works on both Apple Silicon and Intel Macs.
2. Unzip it and move **Nodetty.app** to Applications.
3. Nodetty is not signed by Apple yet, so macOS will say the app is “damaged”. Run this once in Terminal:
   ```bash
   xattr -cr /Applications/Nodetty.app
   ```
4. Open Nodetty. The first tab is a terminal on your own Mac.

## First launch

Nodetty creates its config with a few example servers and cheat sheets:

- **with iCloud Drive:** `iCloud Drive/Nodetty/config.toml`
- **without iCloud Drive:** `~/Library/Application Support/Nodetty/config.toml`

If your `~/.ssh/config` already lists servers, Nodetty offers to import them right away — you pick which ones.
Otherwise it starts with a few examples: delete them and add your own servers with the **＋** button next to the search field (or ⌘N).

**Import from `~/.ssh/config` any time:** menu Terminal → «Импорт из ~/.ssh/config…» (import), or right-click empty space in the tree.
Nodetty copies the address, user, port, key, ProxyJump and the rest of the settings — so imported servers work on your other Macs too.
The config is a plain text file — you can also edit it by hand (✎ button at the top). Nodetty keeps your comments.

## Servers, folders, cheat sheets

- **Connect:** double-click a server, or ⌘K → type a name → Enter.
- **Folders:** the folder button next to ＋ (⇧⌘N). Right-click a folder for «Переименовать» (rename), «Новая подпапка» (subfolder), «Цвет вкладок…» (tab color), «Заметка» (note).
- **Reorder:** drag the ⠿ handle — onto a server to place it above/below, onto a folder to move it inside.
- **Server info:** the ⓘ button shows user, IP, country, hoster and live stats (OS, uptime, load, memory, disk).
- **Cheat sheets:** buttons at the top. Click a command to paste it into the terminal, ⇧-click to run it.
  ＋ at the end of the bar creates a new cheat sheet; select text in the terminal before adding a command to prefill it.
- **Variables in cheat sheets:** write `{{service}}` in a command, and Nodetty asks for the value before running it; `{{service:nginx}}` comes with a default. Values are remembered per server.
- **Command confirmation:** right-click a folder → «Подтверждать команды» (confirm commands), or tick it in the server form. Commands from cheat sheets and notes then run only after you confirm. Pasting a single line without Enter never asks; pasting several lines asks if the terminal would run them right away.
- **Split panes:** ⌘D / ⇧⌘D, up to 4 per tab, or drag a server from the tree onto an edge of the terminal.
- **Availability:** the dot next to a server is green when it answers on its SSH port, red when it doesn't, and hollow for servers behind ProxyJump (not checked). Turn it off in ⚙ → «Терминал» (terminal).
- **Tabs:** drag them to reorder; right-click a tab for «Переподключить» (reconnect), «Дублировать» (duplicate), «Показать в дереве» (reveal in tree), «Закрыть другие» / «Закрыть справа» (close others / to the right).
- **Rename a tab:** double-click it (or right-click → «Переименовать…»), type a name, press Enter; Esc cancels, an empty name brings back the usual one. The name stays while the tab is open — also after a restart and ⇧⌘T — and is gone once you close the tab.
- **Quitting with open connections:** ⌘Q and closing the window ask first; press ⌘Q twice to quit right away. Turn it off in ⚙ → «Терминал». Quitting from the Dock doesn't ask.
- **Your tabs come back:** after a restart Nodetty reopens the same tabs and panes and reconnects. Turn it off in ⚙ → «Терминал».
- **Scrollback:** how many lines you can scroll back in each pane — ⚙ → «Терминал» → «История прокрутки» (default 5,000). More lines use more memory.
- **GPU acceleration:** ⚙ → «Терминал» → «Ускорение видеокартой» (off by default). It may speed up very heavy output, but each visible pane uses about 60 MB more memory.
- **Notes:** ⌘I. Markdown; code blocks get «Копировать» / «Вставить» / «Выполнить» (copy / paste / run) buttons. Don’t keep passwords in notes — they are stored as plain text.

Nodetty uses the system `ssh`, so everything in your `~/.ssh/config` (aliases, keys, ProxyJump) just works.
If a host is defined there, the server’s *Host* field can simply be the alias.

## Passwords and SSH keys

- **Passwords** are stored in the macOS Keychain, never in the config file. Enter one in the server form → «Пароль» (password).
  On first use macOS asks for Keychain access — choose **Always Allow**.
- **Switch to key login:** right-click a server → «Установить мой ключ…» (install my key) Pick an existing key or create a new one,
  log in with the password once, and Nodetty checks that key login works and offers to forget the password.
  RouterOS is supported (the key is uploaded and imported with `/user ssh-keys import`).

## Sync between Macs

Use the same Apple ID with iCloud Drive turned on — Nodetty on every Mac reads the same `iCloud Drive/Nodetty/config.toml`.
Changes made on another Mac appear when you switch back to the window. To use another location (Dropbox, a git repo…),
set the path in ⚙ → «Конфиг» (config) on every Mac.

**Not synced:** passwords (they stay in each Mac’s Keychain), SSH keys, and view settings (font size, sidebar width).

## Moving to a new Mac

1. Install Nodetty as described above.
2. Copy your SSH keys — the config contains only server addresses, not keys. Copy the whole `~/.ssh` folder, then:
   ```bash
   chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_*
   ```
3. Re-enter saved passwords where needed (or switch those servers to keys).

## Upgrading from ShellDeck

Nodetty was called ShellDeck before version 1.0. On the first launch Nodetty:

- copies your config from `iCloud Drive/ShellDeck/` to `iCloud Drive/Nodetty/` (the old file stays, with a note next to it);
- picks up passwords saved by ShellDeck;
- resets view settings (font size, collapsed folders) — your servers are not affected.

Update Nodetty on all your Macs at about the same time: an old ShellDeck keeps using the old file until it is updated.
Then delete `ShellDeck.app` and, when every Mac is updated, the `ShellDeck` folder in iCloud Drive.

## tmux tips

- **Copying from tmux** goes straight to your Mac clipboard (OSC 52). tmux 3.2+ does this out of the box;
  for older versions add to `~/.tmux.conf` on the server:
  ```
  set -g set-clipboard on
  ```
- **Select text over tmux, mc or vim** with the mouse while holding ⌥ (Option).
- **tmux doesn’t fill the window** when the same session is open somewhere else in a smaller window — add:
  ```
  set -g window-size latest
  ```
- **Never lose a session:** put `tmux new -A -s main` into the server’s «Команда при входе» (command on connect). With auto-reconnect,
  a dropped connection brings you back into the same tmux session.

## Keyboard shortcuts

| Action | Keys |
|---|---|
| New local tab | ⌘T, or double-click empty space in the tab bar |
| Bring back a closed tab | ⇧⌘T |
| New server / new folder | ⌘N / ⇧⌘N |
| Find a server | ⌘K |
| Split right / split down | ⌘D / ⇧⌘D |
| Move between panes | ⌥⌘ + arrows |
| Type into all panes of the tab | ⌥⌘I |
| Close pane / close window | ⌘W / ⇧⌘W |
| Next / previous tab | ⌃Tab / ⌃⇧Tab, ⇧⌘] / ⇧⌘[ , or ⌘1…⌘9 |
| Notes | ⌘I |
| Search terminal output / next / previous | ⌘F / ⌘G / ⇧⌘G |
| Copy selection in terminal | ⌘C |
| Select over tmux / mc / vim | ⌥ + drag |
| Terminal font bigger / smaller / reset | ⌘+ / ⌘− / ⌘0 |
| Interface size bigger / smaller / reset | ⌥⌘+ / ⌥⌘− / ⌥⌘0 |
| Settings | ⌘, |
| Reload config | ⇧⌘R |

## Troubleshooting

- **“Nodetty is damaged and can’t be opened”** — run `xattr -cr /Applications/Nodetty.app` (see Install).
- **macOS keeps asking for Keychain access after updates** — expected until the app is signed by Apple; choose **Always Allow**.
- **A server asks for a password every time** — save it in the server form, or better, install your key («Установить мой ключ…»).
- **Server stats say «нужен вход по ключу» (key login required)** — stats use a background connection that can’t ask questions:
  set up key login or save the password.
- **«Сохранённый пароль не подошёл» (saved password didn’t work)** — the password changed on the server; update it in the server form.
- **Config error at the bottom of the sidebar** — the file has a typo (often “smart quotes” added by TextEdit).
  Fix it in a code editor; Nodetty keeps showing the last working version meanwhile.
- **How do I update?** Nodetty tells you when a new version is out (About → «Проверять обновления при запуске» (check for updates on launch)). Download it, quit Nodetty and replace `Nodetty.app` in Applications — your servers and passwords stay.
- **A server's dot is red, but it works** — the check opens a connection to its SSH port; a firewall that only lets your SSH client through can make it look down. The dot doesn't affect connecting.
- **Auto-reconnect is annoying** — turn it off in ⚙ → «Терминал» (terminal). Typing `exit` never triggers it.

## Uninstall

Delete `/Applications/Nodetty.app`. Optionally remove `iCloud Drive/Nodetty/`,
`~/Library/Application Support/Nodetty/`, and the *Nodetty* entries in Keychain Access.

---

# Русский

- [Установка](#установка)
- [Первый запуск](#первый-запуск)
- [Серверы, папки, шпаргалки](#серверы-папки-шпаргалки)
- [Пароли и SSH-ключи](#пароли-и-ssh-ключи)
- [Синхронизация между маками](#синхронизация-между-маками)
- [Переезд на новый Mac](#переезд-на-новый-mac)
- [Переход с ShellDeck](#переход-с-shelldeck)
- [Советы по tmux](#советы-по-tmux)
- [Горячие клавиши](#горячие-клавиши)
- [Если что-то не так](#если-что-то-не-так)
- [Удаление](#удаление)

## Установка

1. Скачайте `Nodetty-X.Y.Z-macos.zip` в разделе [Releases](../../releases/latest). Один файл подходит и для Apple Silicon, и для Intel.
2. Распакуйте и перенесите **Nodetty.app** в «Программы».
3. Nodetty пока не подписан Apple, поэтому macOS скажет, что приложение «повреждено». Один раз выполните в Терминале:
   ```bash
   xattr -cr /Applications/Nodetty.app
   ```
4. Откройте Nodetty. Первая вкладка — терминал вашего мака.

## Первый запуск

Nodetty создаёт конфиг с несколькими примерами серверов и шпаргалок:

- **если включён iCloud Drive:** `iCloud Drive/Nodetty/config.toml`
- **если нет:** `~/Library/Application Support/Nodetty/config.toml`

Если в вашем `~/.ssh/config` уже есть серверы, Nodetty сразу предложит их импортировать — с выбором, какие именно.
Если нет — начнёт с нескольких примеров: удалите их и добавьте свои серверы кнопкой **＋** рядом с поиском (или ⌘N).

**Импорт из `~/.ssh/config` в любой момент:** меню «Терминал» → «Импорт из ~/.ssh/config…» или правый клик по пустому месту дерева.
Nodetty копирует адрес, пользователя, порт, ключ, ProxyJump и остальные настройки — поэтому импортированные серверы работают и на других ваших маках.
Конфиг — обычный текстовый файл, его можно править и руками (кнопка ✎ сверху). Ваши комментарии Nodetty сохраняет.

## Серверы, папки, шпаргалки

- **Подключиться:** двойной клик по серверу или ⌘K → набрать имя → Enter.
- **Папки:** кнопка с папкой рядом с ＋ (⇧⌘N). Правый клик по папке — переименовать, добавить подпапку, задать цвет вкладок или заметку.
- **Порядок:** тяните за ⠿ — на сервер, чтобы встать выше или ниже, на папку, чтобы положить внутрь.
- **Справка о сервере:** кнопка ⓘ — пользователь, IP, страна, хостер и сводка (ОС, аптайм, нагрузка, память, диск).
- **Шпаргалки:** кнопки сверху. Клик по команде вставляет её в терминал, ⇧-клик — выполняет.
  ＋ в конце панели создаёт новую шпаргалку; если перед добавлением команды выделить текст в терминале, он подставится сам.
- **Переменные в шпаргалках:** напишите в команде `{{сервис}}` — перед запуском Nodetty спросит значение; `{{сервис:nginx}}` — со значением по умолчанию. Введённое запоминается для каждого сервера.
- **Подтверждение команд:** правый клик по папке → «Подтверждать команды» или отметка в форме сервера. Тогда команды из шпаргалок и заметок выполняются только после подтверждения. Вставка одной строки без Enter не спрашивает никогда; несколько строк — спрашивает, если терминал выполнил бы их сразу.
- **Разделение экрана:** ⌘D / ⇧⌘D, до 4 панелей во вкладке, или перетащите сервер из дерева на край терминала.
- **Доступность:** точка у сервера зелёная, если он отвечает на порту SSH, красная — если нет, пустая — у серверов за ProxyJump (их не проверить напрямую). Выключить — ⚙ → «Терминал».
- **Вкладки:** перетаскивайте мышью, чтобы поменять порядок; правый клик по вкладке — «Переподключить», «Дублировать», «Показать в дереве», «Закрыть другие» / «Закрыть справа».
- **Имя вкладки:** двойной клик по вкладке (или правый клик → «Переименовать…»), введите имя и нажмите Enter; Esc — отмена, пустое имя возвращает обычное. Имя держится, пока вкладка открыта — и после перезапуска, и после ⇧⌘T, — и пропадает, когда вкладку закрыли.
- **Выход при открытых подключениях:** ⌘Q и закрытие окна сначала спросят; дважды ⌘Q — выйти сразу. Отключить — ⚙ → «Терминал». Выход из Дока не спрашивает.
- **Вкладки возвращаются:** после перезапуска Nodetty открывает те же вкладки и панели и переподключается. Выключить — ⚙ → «Терминал».
- **История прокрутки:** сколько строк можно пролистать назад в каждой панели — ⚙ → «Терминал» → «История прокрутки» (по умолчанию 5 000). Больше строк — больше памяти.
- **Ускорение видеокартой:** ⚙ → «Терминал» (по умолчанию выключено). Может ускорить очень большой вывод, но каждая видимая панель занимает примерно на 60 МБ памяти больше.
- **Заметки:** ⌘I. Markdown; у блоков кода кнопки «Копировать», «Вставить», «Выполнить». Пароли в заметках не храните — они лежат открытым текстом.

Nodetty использует системный `ssh`, поэтому всё из `~/.ssh/config` (алиасы, ключи, ProxyJump) работает как есть.
Если хост описан там, в поле «Хост» достаточно указать алиас.

## Пароли и SSH-ключи

- **Пароли** хранятся в Связке ключей macOS, а не в конфиге. Введите пароль в форме сервера → «Пароль».
  При первом использовании macOS спросит доступ к Связке ключей — выберите **«Разрешать всегда»**.
- **Перейти на вход по ключу:** правый клик по серверу → «Установить мой ключ…». Выберите ключ или создайте новый,
  один раз войдите по паролю — Nodetty проверит, что вход по ключу работает, и предложит забыть пароль.
  RouterOS поддерживается (ключ загружается и импортируется командой `/user ssh-keys import`).

## Синхронизация между маками

Нужны один Apple ID и включённый iCloud Drive — Nodetty на каждом маке читает один и тот же `iCloud Drive/Nodetty/config.toml`.
Правки с другого мака появляются, когда вы возвращаетесь в окно. Чтобы хранить конфиг в другом месте (Dropbox, git-репозиторий…),
укажите путь в ⚙ → «Конфиг» на каждом маке.

**Не синхронизируются:** пароли (они в Связке ключей каждого мака), SSH-ключи и настройки вида (размер шрифта, ширина панели).

## Переезд на новый Mac

1. Установите Nodetty, как описано выше.
2. Перенесите SSH-ключи — в конфиге только адреса серверов, ключей там нет. Скопируйте папку `~/.ssh` целиком, затем:
   ```bash
   chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_*
   ```
3. Заново введите сохранённые пароли там, где нужно (или переведите эти серверы на ключи).

## Переход с ShellDeck

До версии 1.0 Nodetty назывался ShellDeck. При первом запуске Nodetty:

- копирует конфиг из `iCloud Drive/ShellDeck/` в `iCloud Drive/Nodetty/` (старый файл остаётся, рядом — записка);
- подхватывает пароли, сохранённые в ShellDeck;
- сбрасывает настройки вида (размер шрифта, свёрнутые папки) — серверы не затрагиваются.

Обновите Nodetty на всех маках примерно одновременно: старый ShellDeck продолжит работать со старым файлом, пока его не обновят.
Затем удалите `ShellDeck.app`, а когда обновятся все маки — папку `ShellDeck` в iCloud Drive.

## Советы по tmux

- **Копирование из tmux** сразу попадает в буфер обмена мака (OSC 52). В tmux 3.2 и новее работает без настройки;
  для старых версий добавьте на сервере в `~/.tmux.conf`:
  ```
  set -g set-clipboard on
  ```
- **Выделить текст поверх tmux, mc или vim** — мышью с зажатой ⌥ (Option).
- **tmux не на весь экран**, если та же сессия открыта где-то ещё в меньшем окне, — добавьте:
  ```
  set -g window-size latest
  ```
- **Не терять сессию:** впишите `tmux new -A -s main` в поле «Команда при входе» у сервера. Вместе с автопереподключением
  после обрыва связи вы попадёте в ту же сессию tmux.

## Горячие клавиши

| Действие | Клавиши |
|---|---|
| Новая локальная вкладка | ⌘T или двойной клик по пустому месту строки вкладок |
| Вернуть закрытую вкладку | ⇧⌘T |
| Новый сервер / новая папка | ⌘N / ⇧⌘N |
| Найти сервер | ⌘K |
| Разделить вправо / вниз | ⌘D / ⇧⌘D |
| Переход между панелями | ⌥⌘ + стрелки |
| Ввод во все панели вкладки | ⌥⌘I |
| Закрыть панель / окно | ⌘W / ⇧⌘W |
| Следующая / предыдущая вкладка | ⌃Tab / ⌃⇧Tab, ⇧⌘] / ⇧⌘[ , или ⌘1…⌘9 |
| Заметки | ⌘I |
| Поиск по выводу терминала / далее / ранее | ⌘F / ⌘G / ⇧⌘G |
| Копировать выделение в терминале | ⌘C |
| Выделить поверх tmux / mc / vim | ⌥ + мышь |
| Шрифт терминала крупнее / мельче / сброс | ⌘+ / ⌘− / ⌘0 |
| Размер интерфейса крупнее / мельче / сброс | ⌥⌘+ / ⌥⌘− / ⌥⌘0 |
| Настройки | ⌘, |
| Перечитать конфиг | ⇧⌘R |

## Если что-то не так

- **«Приложение Nodetty повреждено и не может быть открыто»** — выполните `xattr -cr /Applications/Nodetty.app` (см. «Установка»).
- **После обновлений macOS снова спрашивает доступ к Связке ключей** — так будет, пока приложение не подписано Apple; выберите «Разрешать всегда».
- **Сервер каждый раз спрашивает пароль** — сохраните его в форме сервера, а лучше установите ключ («Установить мой ключ…»).
- **В сводке «нужен вход по ключу»** — сводка собирается фоновым подключением, которое не может ничего спросить:
  настройте вход по ключу или сохраните пароль.
- **«Сохранённый пароль не подошёл»** — пароль на сервере сменился; обновите его в форме сервера.
- **Ошибка конфига внизу панели** — в файле опечатка (часто «умные» кавычки от TextEdit).
  Исправьте в редакторе кода; пока что Nodetty показывает последнюю рабочую версию.
- **Как обновиться?** Nodetty сам сообщит о новой версии («О программе» → «Проверять обновления при запуске»). Скачайте её, закройте Nodetty и замените `Nodetty.app` в «Программах» — серверы и пароли сохранятся.
- **Точка у сервера красная, а он работает** — проверка открывает соединение на порт SSH; если файрвол пропускает только ваш ssh-клиент, сервер может выглядеть недоступным. На подключение точка не влияет.
- **Мешает автопереподключение** — выключите в ⚙ → «Терминал». Команда `exit` его никогда не вызывает.

## Удаление

Удалите `/Applications/Nodetty.app`. По желанию — папки `iCloud Drive/Nodetty/` и
`~/Library/Application Support/Nodetty/`, а также записи *Nodetty* в «Связке ключей».
