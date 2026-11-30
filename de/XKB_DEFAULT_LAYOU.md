# Применение настроек раскладки клавиатуры (XKB) в различных DE и WM

В Linux нет единого стандарта хранения и применения настроек раскладки на лету. Выбор метода зависит от используемого протокола (X11 или Wayland), окружения рабочего стола (DE) или оконного менеджера (WM).

---

## 1. Общие правила (при запуске утилиты от `root`)

Если ваша программа работает с правами суперпользователя (`root`), а графическая сессия запущена от обычного пользователя (например, `live` или `user`), команды изменения конфигурации **не сработают напрямую**, так как у `root` нет доступа к D-Bus и сокетам дисплея пользователя.

Для выполнения команд от имени активного пользователя используйте обертку:
```bash
# Определение UID пользователя (обычно 1000)
USER_NAME="live"
USER_ID=(id -u "USER_NAME")

# Запуск команды в окружении пользователя (для Wayland и D-Bus)
sudo -u "\(USER_NAME" DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/\)USER_ID/bus" WAYLAND_DISPLAY="wayland-0" <КОМАНДА>
```

---

## 2. Сессии на базе X11 (Xorg)

Работает практически во всех DE и WM под X11 (**XFCE, MATE, Cinnamon, LXQt, i3, Openbox, Bspwm, AwesomeWM** и др.), если не запущен сторонний демон перехвата (например, IBus или Fcitx5).

* **Применение на лету (без перелогина):**
  ```bash
  setxkbmap -layout us,ru -option "" -option grp:alt_shift_toggle
  ```
  *(Примечание: пустой флаг `-option ""` нужен для сброса старых опций перед установкой новых).*

* **Системное сохранение (после перезагрузки/перелогина):**
  Создается файл `/etc/X11/xorg.conf.d/00-keyboard.conf` с помощью команды:
  ```bash
  localectl set-x11-keymap us,ru pc105 "" grp:alt_shift_toggle
  ```

---

## 3. Wayland: Композиторы (wlroots, Smithay и независимые WM)

Эти оконные менеджеры используют библиотеку `libxkbcommon` и управляются через собственные конфиги или IPC.

### Niri
* **Файлы конфигурации (формат KDL):**
  * Пользовательский: `~/.config/niri/config.kdl`
  * Системный (если нет пользовательского): `/etc/niri/config.kdl`
* **Формат записи в конфиг:**
  ```kdl
  input {
      keyboard {
          xkb {
              layout "us,ru"
              options "grp:alt_shift_toggle"
          }
      }
  }
  ```
* **Применение на лету:**
  * Niri **автоматически отслеживает сохранение** `config.kdl` и применяет новую раскладку мгновенно.
  * Если секция `xkb {}` в конфиге пуста, Niri берет системные настройки напрямую из `systemd-localed` (можно задать через `localectl set-x11-keymap ...`).
  * Принудительная перезагрузка конфига или подгрузка другого файла:
    ```bash
    niri msg action load-config-file --path ~/.config/niri/config.kdl
    ```

### Labwc
* **Файлы конфигурации:**
  * Пользовательский: `~/.config/labwc/environment` (имеет наивысший приоритет)
  * Системный: `/etc/xdg/labwc/environment`
* **Формат записи:**
  ```ini
  XKB_DEFAULT_LAYOUT=us,ru
  XKB_DEFAULT_OPTIONS=grp:alt_shift_toggle
  ```
* **Применение на лету:**
  ```bash
  labwc --reconfigure
  # Или от имени root:
  pkill -HUP -u <USER_NAME> labwc
  ```

### Sway
* **Файл конфигурации:** `~/.config/sway/config` (или инклуды в `~/.config/sway/config.d/`)
* **Формат записи в конфиг:**
  ```sway
  input * {
      xkb_layout "us,ru"
      xkb_options "grp:alt_shift_toggle"
  }
  ```
* **Применение на лету (через IPC без редактирования файла или после):**
  ```bash
  swaymsg input "*" xkb_layout "us,ru"
  swaymsg input "*" xkb_options "grp:alt_shift_toggle"
  ```

### Hyprland
* **Файл конфигурации:** `~/.config/hypr/hyprland.conf`
* **Формат записи в конфиг:**
  ```ini
  input {
      kb_layout = us,ru
      kb_options = grp:alt_shift_toggle
  }
  ```
* **Применение на лету (через `hyprctl`):**
  ```bash
  hyprctl keyword input:kb_layout "us,ru"
  hyprctl keyword input:kb_options "grp:alt_shift_toggle"
  ```

### Wayfire
* **Файл конфигурации:** `~/.config/wayfire.ini` (Wayfire автоматически отслеживает изменения этого файла и применяет их на лету).
* **Формат записи в конфиг:**
  ```ini
  [input]
  xkb_layout = us,ru
  xkb_options = grp:alt_shift_toggle
  ```

---

## 4. Wayland и X11: Полноценные DE (Desktop Environments)

Крупные DE игнорируют системные файлы и переменные `XKB_DEFAULT_*`, управляя раскладкой через собственные демоны и базы данных настроек.

### GNOME (Wayland и X11)
Управление происходит через `dconf` / `gsettings`. Применяется **мгновенно на лету**.
* **Установка раскладок:**
  ```bash
  gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('xkb', 'ru')]"
  ```
* **Установка комбинации переключения:**
  ```bash
  gsettings set org.gnome.desktop.input-sources xkb-options "['grp:alt_shift_toggle']"
  ```

### KDE Plasma 5 / 6 (Wayland и X11)
* **Файл конфигурации:** `~/.config/kxkbrc`
* **Формат записи:**
  ```ini
  [Layout]
  DisplayNames=,
  LayoutList=us,ru
  Options=grp:alt_shift_toggle
  ResetOldOptions=true
  Use=true
  ```
* **Применение на лету (через D-Bus):**
  * Для **Plasma 6**:
    ```bash
    qdbus6 org.kde.keyboard /Layouts reconfigure
    ```
  * Для **Plasma 5**:
    ```bash
    qdbus org.kde.keyboard /Layouts reconfigure
    ```

### XFCE (Wayland / X11)
* **В X11:** Настройки хранятся в канале `xfconf` (`keyboard-layout`). Применение на лету:
  ```bash
  xfconf-query -c keyboard-layout -p /Default/XkbDisable -n -t bool -s false
  xfconf-query -c keyboard-layout -p /Default/XkbLayout -n -t string -s "us,ru"
  xfconf-query -c keyboard-layout -p /Default/XkbOptions/Group -n -t string -s "grp:alt_shift_toggle"
  ```
* **В Wayland:** Современный XFCE использует `labwc` в качестве композитора и генерирует конфиг на основе настроек `xfconf`, поэтому достаточно обновить `xfconf` (командами выше) и перезагрузить конфигурацию `labwc` (`labwc -r`).

### Cinnamon (X11 / экспериментальный Wayland)
Управление через `gsettings` (применяется на лету):
```bash
gsettings set org.gnome.libgnomekbd.keyboard layouts "['us', 'ru']"
gsettings set org.gnome.libgnomekbd.keyboard options "['grp\tgrp:alt_shift_toggle']"
```

### MATE (X11 / Wayland)
Управление через `gsettings` (применяется на лету):
```bash
gsettings set org.mate.peripherals-keyboard-xkb.kbd layouts "['us', 'ru']"
gsettings set org.mate.peripherals-keyboard-xkb.kbd options "['grp\tgrp:alt_shift_toggle']"
```

### LXQt (X11 / Wayland)
* **В X11:** Использует файл `~/.config/lxqt/session.conf` (секция `[Keyboard]`), но на лету применяется через `setxkbmap`.
* **В Wayland:** Зависит от выбранного композитора (обычно `labwc`, `kwin_wayland` или `wayfire` — см. соответствующие разделы выше).

---

## 5. Сводная таблица определения окружения

Для автоматического выбора метода в вашей программе можно ориентироваться на переменные окружения текущей сессии:

| Переменная | Значение | Среда / Протокол |
| :--- | :--- | :--- |
| `$XDG_SESSION_TYPE` | `x11` | Использовать `setxkbmap` + `localectl` (если не GNOME/KDE) |
| `$XDG_SESSION_TYPE` | `wayland` | Смотреть `$XDG_CURRENT_DESKTOP` или сокеты WM |
| `$XDG_CURRENT_DESKTOP` | `GNOME` / `ubuntu:GNOME` | Использовать `gsettings` |
| `$XDG_CURRENT_DESKTOP` | `KDE` | Править `~/.config/kxkbrc` + `qdbus` |
| `$XDG_CURRENT_DESKTOP` | `XFCE` | Использовать `xfconf-query` (+ `labwc -r` на Wayland) |
| `$XDG_CURRENT_DESKTOP` | `niri` (или есть `$NIRI_SOCKET`) | Править `~/.config/niri/config.kdl` (live-reload) |
| `$XDG_CURRENT_DESKTOP` | `labwc` (или есть `$LABWC_PID`) | Править `labwc/environment` + `labwc -r` |
| `$SWAYSOCK` | *(не пусто)* | Использовать `swaymsg` |
| `$HYPRLAND_INSTANCE_SIGNATURE` | *(не пусто)* | Использовать `hyprctl` |
