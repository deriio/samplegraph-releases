<div align="center">

# SampleGraph

**Быстрый локальный браузер сэмплов и MIDI с картой похожести для Windows и macOS**

Вся библиотека из 10 000+ звуков на одном экране: похожие сэмплы лежат рядом, прослушивание работает по наведению, а нужный звук перетаскивается прямо в любую DAW.

[![Latest Release](https://img.shields.io/github/v/release/deriio/samplegraph-releases?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C&color=B8E06A&style=for-the-badge)](https://github.com/deriio/samplegraph-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows%20%7C%20macOS-Desktop-222222?style=for-the-badge)](https://github.com/deriio/samplegraph-releases/releases/latest)
[![Offline](https://img.shields.io/badge/%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE-%D0%91%D0%B5%D0%B7%20%D0%BF%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D0%BE%D0%BA%20%D0%B8%20%D1%82%D0%B5%D0%BB%D0%B5%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%B8-333333?style=for-the-badge)](#-особенности)

**[Скачать последнюю версию →](https://github.com/deriio/samplegraph-releases/releases/latest)**

[Возможности](#-возможности) · [Режимы карты](#-режимы-карты) · [Скачать и установить](#-скачать-и-установить) · [Управление](#-управление-картой) · [Сообщить о баге](#-обратная-связь) · **[English](#english)**

</div>

![Карта похожести SampleGraph](assets/similarity-map.jpg)

---

## ✨ Возможности

- **Карта похожести (UMAP).** Вся библиотека сэмплов визуализируется в виде облака точек: похожие по звучанию файлы лежат рядом — нашёл одну хорошую бочку, и рядом ещё двадцать вариантов. Цвет точки отражает категорию, размер — длительность, а при отдалении видны подписи кластеров.
- **Режим «Оси».** Раскладывайте библиотеку по акустическим параметрам (например, *Сложность × Яркость* или *Длина × Яркость*), чтобы моментально находить короткие one-shot, тёмные басы или яркую перкуссию.
- **Большие библиотеки без тормозов.** Быстрый индекс, анализ в фоне и локальный кэш: повторный запуск открывает карту без пересчёта, а сохранённый анализ не пропадает при удалении или отключении папки.
- **Мгновенное превью аудио и список похожих.** Прослушивание по наведению, интерактивная волновая форма, автоопределение **BPM** и **тональности**, просмотр формата (`кГц / бит / каналы`) и список ближайших похожих сэмплов с процентом совпадения.
- **Работа с MIDI.** Мгновенное MIDI-превью прямо внутри программы, свой BPM, скорость `½× / 1× / 2×`, сетка тактов, замок инструмента, фильтры и коллекции для MIDI.
- **Драм-кит с пэдами.** Собирайте собственные киты и подборки из своих сэмплов прямо в SampleGraph.
- **Удобный отбор и перетаскивание в DAW.** Переключатель `Все / One-shot / Лупы`, категории, быстрый поиск (`Ctrl+F`), *Избранное*, *История*, пользовательские коллекции, *Корзинка* (чтобы перетащить пачку звуков сразу), режим **«Поверх окон»** и прямой drag-and-drop в любую DAW (Bitwig, Ableton Live, FL Studio, Reaper, Cubase и др.).
- **Всё локально.** Без облаков, регистраций, подписок и телеметрии. Русский и английский интерфейс, цветовые темы, автообновление из программы на Windows.

**Поддерживаемые форматы:** `WAV`, `AIFF / AIF`, `MP3`, `FLAC`, `OGG`, `MIDI`.

---

## 🗺️ Режимы карты

Помимо облака похожести (на скриншоте выше), можно переключаться в режим **«Оси»** и выбирать, какие свойства звука откладывать по `X` и `Y`:

| Сложность × Яркость | Длина × Яркость |
| :---: | :---: |
| ![Режим Оси: Сложность и Яркость](assets/axes-complexity-brightness.jpg) | ![Режим Оси: Длина и Яркость](assets/axes-length-brightness.jpg) |

---

## ⬇️ Скачать и установить

**[Перейти к последнему релизу →](https://github.com/deriio/samplegraph-releases/releases/latest)**

| Платформа | Файл установщика |
| --- | --- |
| **Windows 10 / 11 (x64)** | `SampleGraph-Setup-<версия>.exe` |
| **macOS, Apple Silicon (M1–M4)** | `SampleGraph-<версия>-mac-arm64.dmg` |
| **macOS, Intel (x64)** | `SampleGraph-<версия>-mac-x64.dmg` |

> [!NOTE]
> **Сборка пока не имеет цифровой подписи (бета-версия):**
> - **Windows:** если появится предупреждение SmartScreen, нажмите **«Подробнее» → «Выполнить в любом случае»**. Начиная с `v0.3.0`, обновления можно устанавливать прямо из программы.
> - **macOS:** перенесите `SampleGraph.app` в папку **«Программы» (Applications)**, затем выполните в Терминале:
>   ```bash
>   xattr -cr /Applications/SampleGraph.app
>   ```

---

## 🖱️ Управление картой

| Действие | Управление |
| --- | --- |
| Масштаб к курсору | Колесо мыши |
| Перемещение по карте | Зажатое колесо мыши или правая кнопка |
| Показать всю карту | Двойной клик по пустому месту |
| Быстрый поиск по имени и папке | `Ctrl + F` (или `Cmd + F` на macOS) |

---

## 💬 Обратная связь

Нашли ошибку или есть идея, как сделать SampleGraph удобнее?  
Откройте задачу в разделе **[Issues](https://github.com/deriio/samplegraph-releases/issues)** — укажите вашу ОС, версию программы и шаги для воспроизведения.

---

<a id="english"></a>

## 🌍 English

**SampleGraph** is a fast, local sample & MIDI browser with a 2D similarity map for **Windows** and **macOS**.

### Key Features
- **Similarity Map (UMAP):** Explore 10,000+ samples on a single canvas where similar sounds sit next to each other. Color encodes category, size encodes length, with automatic cluster labels.
- **Axes Mode:** Plot your entire library by acoustic features (e.g. *Complexity × Brightness*, *Length × Brightness*) to locate punchy one-shots, dark basses, or bright tops instantly.
- **Built for Large Libraries:** Fast indexing, background audio analysis, cached map layout (no recalculation on restart), and preserved analysis even when folders are disconnected or removed.
- **Instant Audio & MIDI Preview:** Hover-to-preview, waveform view, BPM & key detection, similar-samples list with similarity percentage, instant MIDI playback with custom BPM, `½× / 1× / 2×` speed, bar grid, instrument lock, filters, and MIDI collections.
- **Built-in Drum Kit Pads:** Audition and assemble custom drum kits from your own samples.
- **DAW-Ready Workflow:** Drag and drop directly into any DAW (Bitwig, Ableton Live, FL Studio, etc.), batch-collect in the Basket, use *Always on Top*, Favorites, History, and custom collections.
- **100% Local & Free Beta:** No accounts, no cloud, no telemetry. Supports `WAV`, `AIFF/AIF`, `MP3`, `FLAC`, `OGG`, and `MIDI`. Russian & English UI.

### Download
Grab the latest installer from **[Releases](https://github.com/deriio/samplegraph-releases/releases/latest)**:
- **Windows 10/11 (x64):** `SampleGraph-Setup-<version>.exe` *(built-in auto-updater on Windows)*
- **macOS Apple Silicon (M1–M4):** `SampleGraph-<version>-mac-arm64.dmg`
- **macOS Intel (x64):** `SampleGraph-<version>-mac-x64.dmg`

*Builds are currently unsigned (free beta): on Windows click **More info → Run anyway** in SmartScreen; on macOS drag to Applications and run `xattr -cr /Applications/SampleGraph.app`.*

Bug reports & feature requests are welcome in **[Issues](https://github.com/deriio/samplegraph-releases/issues)**.

---

<div align="center">
<sub>Бесплатная бета · Free beta · © 2026 deriio. Все права защищены / All rights reserved.</sub>
</div>
