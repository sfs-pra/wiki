# Подборка утилит на GTK4 / libadwaita и аналогов для Wayland (с фокусом на labwc)

<!-- toc -->
- [1. Панели, оболочки и виджет-фреймворки](#1-панели-оболочки-и-виджет-фреймворки)
- [2. Управление Wi-Fi и сетью](#2-управление-wi-fi-и-сетью)
- [3. Внешний вид и темы (аналоги LXAppearance)](#3-внешний-вид-и-темы-аналоги-lxappearance)
- [4. Настройка мониторов (аналоги LXRandR / ARandR)](#4-настройка-мониторов-аналоги-lxrandr--arandr)
- [5. Настройка labwc и раскладок клавиатуры](#5-настройка-labwc-и-раскладок-клавиатуры)
- [Базовая настройка раскладки в labwc без сторонних утилит](#базовая-настройка-раскладки-в-labwc-без-сторонних-утилит)
<!-- /toc -->

Итоговый справочник по панелям, апплетам сети и утилитам настройки рабочего окружения на базе **GTK4 / libadwaita** и совместимых альтернативах для композитора **labwc** (`wlroots`).

---

## 1. Панели, оболочки и виджет-фреймворки

| Проект | Стек | Совместимость с labwc | Описание и особенности |
| :--- | :--- | :--- | :--- |
| **[Agwaita](https://github.com/gouvinb/agwaita)** | Rust, GTK4, libadwaita, `gtk4-layer-shell` | Частичная (отрисовка и Quick Settings работают) | Полноценная оболочка: верхняя панель, лаунчер, быстрые настройки (Wi-Fi, звук, яркость) и уведомления. Изначально ориентирована на Niri, на labwc модули воркспейсов ограничены. |
| **[Niti](https://altlinux.space/plafonlinux/Niti)** | Go (`gotk4`), GTK4, libadwaita | Ограниченная | Легковесная панель в одном бинарнике с треем и MPRIS. Управляется через IPC Niri, поэтому на labwc не видит окна и рабочие столы. |
| **[Astal / AGS](https://aylur.github.io/ags/)** | TypeScript / Vala, GTK4, libadwaita | Полная (при ручной настройке) | Конструктор оболочек и панелей. Для отображения списка окон на labwc нужно использовать модуль протокола `wlr-foreign-toplevel-management`. |
| **[Ignis](https://github.com/ignis-sh/ignis)** | Python, Blueprint, GTK4, libadwaita | Полная (при ручной настройке) | Фреймворк для создания панелей и системных виджетов на нативных компонентах libadwaita поверх `gtk4-layer-shell`. |
| **[WaybarConf](https://github.com/ronmurphy/waybarconf)** | GTK4, libadwaita | Полная (через Waybar) | Визуальный редактор конфигурации и CSS-стилей для классической панели **Waybar** (сама Waybar остаётся на GTK3, но легко стилизуется под Adwaita). |
| **[Wapanel](https://github.com/Firstbober/wapanel)** | C / GTK, `layer-shell` | Полная | Легковесная панель задач и статуса для стековых композиторов на базе `wlroots` (Wayfire, labwc) с поддержкой CSS-тем. |

---

## 2. Управление Wi-Fi и сетью

| Проект | Стек | Описание и особенности |
| :--- | :--- | :--- |
| **[Network Manager Sidebar](https://github.com/Relz/network-manager-sidebar)** | GTK4, libadwaita, NetworkManager | Выдвижная боковая панель: сканирование сетей, ввод паролей, управление VPN (включая WireGuard и AmneziaWG) и просмотр параметров сети. Удобно запускать по клику из Waybar. |
| **[nm-wifi-gui](https://github.com/Santoxjon/nm-wifi-gui)** | Rust, GTK4, libadwaita (`nmcli`) | Минималистичный Wayland-совместимый GUI для подключения к Wi-Fi, сортировки сетей по уровню сигнала и управления сохранёнными точками. |
| **[Adwaita Network](https://github.com/PlayRood32/adw-network)** | Rust, GTK4, libadwaita | Простой менеджер беспроводных подключений и создания точки доступа (Hotspot) в нативном дизайне Adwaita. |
| **[wifi-manager](https://github.com/Vijay-papanaboina/wifi-manager)** | Rust, GTK4, `gtk4-layer-shell` | Всплывающая панель быстрых настроек для Wayland: управление Wi-Fi (NetworkManager), Bluetooth (BlueZ), звуком, яркостью и ночным режимом (`wlr-gamma-control`). |
| **[Twinfi](https://github.com/krotrn/twinfi)** | GTK4, NetworkManager | Утилита (CLI + GTK4 GUI) для раздачи Wi-Fi Hotspot без отключения от текущей беспроводной сети (режим AP+STA / Wi-Fi Direct). |

---

## 3. Внешний вид и темы (аналоги LXAppearance)

| Проект | Стек | Назначение и особенности |
| :--- | :--- | :--- |
| **[nwg-look](https://github.com/nwg-piotr/nwg-look)** | Go, GTK3 | Главный прямой аналог `lxappearance` для `wlroots`-композиторов. Меняет темы GTK, иконки, курсоры, шрифты и корректно записывает их в `gsettings` и конфиги GTK3/GTK4. |
| **[linux-gtk4-theme-switcher](https://github.com/miro011/linux-gtk4-theme-switcher)** | GTK4 / Python | Переключатель светлой/тёмной схемы и кастомных стилей для приложений GTK4 и libadwaita. |
| **Gradience** *(архив / форки)* | Python, GTK4, libadwaita | Настройка цветовых палитр и CSS-переменных libadwaita через `~/.config/gtk-4.0/gtk.css` (перекрашивание стандартной Adwaita в Nord, Catppuccin и др.). |
| **[labwc-themes](https://github.com/labwc/labwc-themes)** | Темы оформления окон (SSD) | Официальный набор тем заголовков и рамок окон для labwc, включая `labAdwaita`, `labAdwaita-dark` и `labAdwaita-Papirus-dark`. |
| **[labwc-adwaita](https://github.com/davidphilipbarr/labwc-adwaita)** | Темы оформления окон (SSD) | Альтернативный набор тем оформления окон для labwc, максимально точно повторяющий таблицы стилей libadwaita. |

> **Важно для labwc:** Чтобы приложения на GTK4 / libadwaita корректно применяли тёмную тему и системные настройки, в системе должны быть установлены и запущены порталы `xdg-desktop-portal-gtk` и `xdg-desktop-portal-wlr`.

---

## 4. Настройка мониторов (аналоги LXRandR / ARandR)

| Проект | Стек | Назначение и особенности |
| :--- | :--- | :--- |
| **[kanshi-gtk4](https://github.com/grigio/kanshi-gtk4)** | GTK4, libadwaita | Графический конфигуратор экранов на libadwaita для labwc, Sway и Niri. Позволяет визуально расставлять мониторы, менять частоту/масштаб и сохранять профили в `~/.config/kanshi/config`. |
| **[wdisplays](https://github.com/artizirk/wdisplays)** | C, GTK3 | Классический визуальный конфигуратор выходов через `wlr-output-management`. Меняет параметры «на лету», но не сохраняет конфиг между перезагрузками. |
| **[wayland-displays](https://github.com/heyzec/wayland-displays)** | C, GTK3 | Визуальный редактор раскладки экранов и CLI-инструмент для Wayland-композиторов. |
| **[kanshi](https://sr.ht/~emersion/kanshi/)** | C (фоновый демон) | Аналог `autorandr`: автоматически применяет сохранённые профили мониторов при старте labwc и при подключении кабелей. |

---

## 5. Настройка labwc и раскладок клавиатуры

| Проект | Стек | Назначение и особенности |
| :--- | :--- | :--- |
| **[labwc-tweaks](https://github.com/labwc/labwc-tweaks)** | C++, Qt6 | Официальный графический конфигуратор параметров labwc (включая раскладки клавиатуры, темы, настройки мыши и окон). |
| **[labwc-tweaks-gtk](https://github.com/labwc/labwc-tweaks-gtk)** | C, GTK3 *(в архиве с августа 2026)* | Предыдущая GTK3-версия конфигуратора с вкладкой настройки языков и раскладок (`stack-lang.c`). Доступна для сборки из исходников и в виде форков. |
| **[Labconf](https://github.com/labwc/labwc/discussions/3501)** | GTK3 | Сторонний графический конфигуратор для labwc в духе классического `obconf`. |
| **[WaySwitch](https://github.com/Wetoshkin/WaySwitch)** | Python, GTK4, libadwaita | Аналог Punto Switcher для Wayland с поддержкой labwc: автоисправление раскладки, ручное переключение и индикатор языка для панели. |
| **[keyboard-layout](https://github.com/johanmalm/keyboard-layout)** | C | Консольная утилита от разработчика labwc для получения текущей активной раскладки через протоколы Wayland (используется в модулях панелей). |
| **[wl-kbd](https://github.com/sfs-pra/wl-kbd)** | C / Wayland | Лёгкий индикатор и переключатель раскладки для системного трея Wayland. |

---

## Базовая настройка раскладки в labwc без сторонних утилит

1. **Файл `~/.config/labwc/environment`** (задание языков и клавиши переключения):
   ```ini
   XKB_DEFAULT_LAYOUT=us,ru
   XKB_DEFAULT_OPTIONS=grp:alt_shift_toggle
   ```
2. **Файл `~/.config/labwc/rc.xml`** (запоминание раскладки отдельно для каждого окна):
   ```xml
   <keyboard layoutScope="window" />
   ```
