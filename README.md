<p align="center">
  <img src="banner.svg" alt="ОС-Блок-схема" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/блоков-198-00f5a0?style=for-the-badge" alt="blocks"/>
  <img src="https://img.shields.io/badge/ромбов-37-00d9f5?style=for-the-badge" alt="diamonds"/>
  <img src="https://img.shields.io/badge/названий-~490-a855f7?style=for-the-badge" alt="names"/>
  <img src="https://img.shields.io/badge/покрытие-~92%25-f59e0b?style=for-the-badge" alt="coverage"/>
  <img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="license"/>
</p>

<p align="center">
  <a href="flowchart.svg"><b>Основная SVG</b></a> ·
  <a href="flowchart.png"><b>PNG</b></a> ·
  <a href="flowchart.pdf"><b>PDF</b></a> ·
  <a href="flowchart_simple.svg"><b>Упрощённая SVG</b></a> ·
  <a href="flowchart_simple.png"><b>PNG</b></a> ·
  <a href="flowchart_simple.pdf"><b>PDF</b></a> ·
  <a href="flowchart.mmd"><b>Mermaid</b></a> ·
  <a href="flowchart.dot"><b>Graphviz DOT</b></a>
</p>

# ОС-Блок-схема

Визуальная блок-схема выбора операционной системы: **СТАРТ → вопросы → ветка → конкретные ОС/дистрибутивы**. Не «топ-10», а большая карта решений с характером.

## Что внутри

- **198** блоков-ответов и **37** ромбов-вопросов.
- **~490** названий систем/дистрибутивов/семейств.
- Основная схема + упрощённая версия.
- Форматы для просмотра и редактирования: SVG/PNG/PDF + исходники DOT/Mermaid.

## Как читать схему

| Элемент | Значение |
|---|---|
| Чёрный овал | СТАРТ / ФИНИШ |
| Жёлтый ромб | Вопрос магистрали (главная цепочка) |
| Оранжевый ромб | Уточняющий вопрос внутри ветки |
| Цветной прямоугольник | Ответ: дистрибутивы/ОС + короткая характеристика |
| Серая заливка | Мёртвые/легендарные варианты |
| Сплошная стрелка | `да / нет` |
| Пунктир | Равноценная альтернатива |

Схема задумана как **вертикальный плакат-лесенка**: читается сверху вниз.

## Логика маршрута

```mermaid
flowchart TD
  START([СТАРТ]) --> G{Игры AAA?}
  G -- да --> GAMING[Гейминг: Windows / Bazzite / SteamOS / Nobara...]
  G -- нет --> H{Слабый ПК?}
  H -- да --> HW[Лёгкие системы: antiX / Puppy / Alpine...]
  H -- нет --> S{Сервер / NAS / homelab?}
  S -- да --> SRV[Proxmox / TrueNAS / OpenWrt...]
  S -- нет --> P{Анонимность / пентест?}
  P -- да --> PRIV[Tails / Qubes / Kali...]
  P -- нет --> C{Творчество / код / офис / Apple / экзотика}
  C --> FIN([ФИНИШ])
```

## Файлы

| Файл | Назначение |
|---|---|
| `flowchart.svg/png/pdf` | Основная схема |
| `flowchart_simple.svg/png/pdf` | Упрощённая схема |
| `flowchart.dot` | Исходник Graphviz (основная) |
| `flowchart_simple.dot` | Исходник Graphviz (упрощённая) |
| `flowchart.mmd` | Mermaid-версия |
| `banner.svg` | Баннер репозитория |
| `wiki_raw/` | Сырые данные/скрипты сбора |

## Пересборка

```bash
# основная
dot -Tsvg flowchart.dot -o flowchart.svg
python3 wiki_raw/svg_label_backing.py
rsvg-convert -w 16000 flowchart.svg -o flowchart.png
rsvg-convert -f pdf flowchart.svg -o flowchart.pdf

# упрощённая
dot -Tsvg flowchart_simple.dot -o flowchart_simple.svg
rsvg-convert -w 4000 flowchart_simple.svg -o flowchart_simple.png
rsvg-convert -f pdf flowchart_simple.svg -o flowchart_simple.pdf
```

Зависимости для пересборки: Graphviz (`dot`), Python 3, `rsvg-convert` (librsvg).

## Лицензия

MIT.
