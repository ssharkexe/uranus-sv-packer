<div align="center">
  <img src="assets/app-icon.png" width="160" alt="Uranus .SV packer">
</div>

# Uranus .SV packer

**Uranus .SV packer** (`svtool`) — универсальный сборщик и разборщик прошивок **QNX-приборок Geely** (файлы `*.sv`, например `app.sv` — прошивка пользовательского раздела). Перетащите пакет в окно — утилита проверит его по формату, распакует в папку, а после правки файлов соберёт обратно с самопроверкой. Плюс CLI для скриптов. macOS / Windows / Linux.

![версия](https://img.shields.io/badge/версия-1.0-388bfd?style=flat-square)
![платформа](https://img.shields.io/badge/платформа-macOS%20·%20Windows%20·%20Linux-161b22?style=flat-square)
![назначение](https://img.shields.io/badge/QNX%20приборки-Geely-161b22?style=flat-square)
![GUI](https://img.shields.io/badge/GUI-Go%20%2B%20Fyne-1f883d?style=flat-square)
![лицензия](https://img.shields.io/badge/лицензия-проприетарная-E5484D?style=flat-square)

## 📥 Скачать 1.0

| Файл | ОС |
|------|----|
| [UranusSVpacker-Windows.exe](https://github.com/ssharkexe/uranus-sv-packer/releases/download/v1.0/UranusSVpacker-Windows.exe) | Windows 10/11 (x64) |
| [UranusSVpacker-macOS.zip](https://github.com/ssharkexe/uranus-sv-packer/releases/download/v1.0/UranusSVpacker-macOS.zip) | macOS (Apple Silicon и Intel) — внутри приложение UranusSVPacker.app |
| [UranusSVpacker-Linux](https://github.com/ssharkexe/uranus-sv-packer/releases/download/v1.0/UranusSVpacker-Linux) | Linux (x64) |

## ✨ Возможности

| Раздел | Функция |
|--------|---------|
| **Проверка** | файл прошивки перед работой проверяется на целостность |
| **Распаковка** | прошивка распаковывается в обычную папку с файлами; рядом появляется служебный файл манифеста — не удаляйте и не переименовывайте его |
| **Сборка** | папка собирается обратно в пакет оригинального формата; меняется только содержимое файлов — сам набор файлов должен остаться прежним |
| **Самопроверка** | собранный файл автоматически проверяется: зелёная галочка — всё готово, иначе конкретный список проблем |
| **Фоны приборки** | 13 пар «день/ночь»: 1–3 системные, 4–12 праздничные, 13 Passion. Любое изображение (png/jpg/webp/bmp/gif) подгоняется под нужный размер и формат |
| **Интерфейс** | drag-n-drop, история файлов, выбор языка интерфейса, тёмная тема |
| **Консоль** | те же операции из командной строки — для скриптов |

## 🖥️ Использование

**Окно**: перетащите `.sv` → пакет проверяется и распаковывается в `<файл>.tree` рядом; правьте файлы (замена по тем же именам); «Собрать пакет» → `<файл>.new.sv` + самопроверка. Исходный пакет не изменяется.

**CLI**:

```sh
svtool inspect app.sv --list          # футер, MD5, состав tar
svtool unpack app.sv tree             # распаковать в папку tree
svtool pack tree app.new.sv           # строгая сборка из дерева
svtool verify app.new.sv tree         # самопроверка собранного пакета
svtool bg-list tree                   # фоны приборки (пары день/ночь)
svtool bg-set tree 5 day new.jpg      # замена фона (конвертация в PNG)
svtool selftest                       # проверка утилиты
```

## 🎨 Фоны приборки

После распаковки утилита показывает все темы из `base/app/rc_hmi/BG`:

| Блок | Темы |
|------|------|
| **Системные** | 1–3 |
| **Праздничные** | 4–12 |
| **Passion** | 13 |

Каждая тема — пара «день/ночь». Клик по миниатюре открывает выбор изображения: png/jpg/jpeg/webp/bmp/gif конвертируется в PNG и масштабируется под размер исходного фона (1280×480). Заменённая тема помечается. Фоны записываются полноэкранными (без скруглений) — скруглены только миниатюры в интерфейсе.

## 🚗 Совместимость

Проверено на **Geely Coolray SX11A3**. Прошивка подходит для любых цветных приборных панелей SX11A3. Готовый пакет устанавливается штатным USB-обновлением приборки; для сборки рабочего пакета используйте базу той же версии прошивки.

## 📄 Лицензия

Проприетарная — см. [LICENSE.md](LICENSE.md). © 2026 sharkexe, все права защищены. Запрещены модификация, декомпиляция/деобфускация (в том числе с применением ИИ-инструментов) и распространение; разрешено личное использование по прямому назначению.

## 💖 Автор и поддержка

**by sharkexe** — [github.com/ssharkexe](https://github.com/ssharkexe)

Если инструмент полезен — поддержите разработку:

| Способ | Реквизит |
|--------|----------|
| CloudTips | [pay.cloudtips.ru/p/314c11cd](https://pay.cloudtips.ru/p/314c11cd) |
| USDT (TRC20) | `TXgD7ioVxnsvuQPwAo6LHVjCUQxM9exmjS` |
| USDT (ERC20) | `0x2CB9aF560B9F5785BF6B1712D63A103B44e7417B` |

## 🔗 Связанные проекты

- [Uranus](https://github.com/ssharkexe/uranus) — приложение-компаньон для головного устройства
- [uranus-dim-os](https://github.com/ssharkexe/uranus-dim-os) — прошивка приборки (DIM) для Geely Coolray SX11A3
