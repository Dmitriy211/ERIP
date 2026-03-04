# ERIP

Простой проект для сбора и подготовки данных по игре Risk of Rain 2.

В проекте 2 части:
- `RoR2/` - плагин `ScienceKit` (собирает игровые события).
- `Python/` - скрипты для подготовки и объединения датасета.

## Быстрый старт (самый простой вариант)

Если вам просто нужен готовый датасет:

1. Откройте файл `DATASET.csv` в корне проекта.

На этом всё.

## Что нужно для запуска скриптов

Рекомендуется использовать виртуальное окружение `python_env`.

```bash
python3 -m venv python_env
source python_env/bin/activate
```

После работы:

```bash
deactivate
```

Установите Python 3.10+ и зависимости:

```bash
pip install pandas tqdm torch torchvision scikit-image face-recognition
```

Если хотите считать эмоции (`image_emotion.py`), нужна ещё модель `emonet` в папке `Python/emonet`.

## Как запустить обработку данных (Python)

Ниже типичный порядок:

1. Конвертация сырых логов в CSV (если у вас исходники `.log`):

```bash
python Python/data_convertation.py --path /путь/к/папке/с/логами
```

2. Подготовка изображений лица:

```bash
python Python/image_preparation.py --path /путь/к/картинкам
```

3. Расчёт эмоций по изображениям:

```bash
python Python/image_emotion.py --path /путь/к/картинкам/processed/
```

4. Подготовка пульса:

```bash
python Python/heart_rate_preparation.py --path /путь/к/Heartrate.csv
```

5. Объединение игровых признаков в `final.csv`:

```bash
python Python/data_joining.py --path /путь/к/папке/эксперимента
```

6. Объединение всех `final.csv` в общий `Combined.csv`:

```bash
python Python/data_joining2.py --path /путь/к/папке/с/несколькими/запусками
```

## Как запустить плагин ScienceKit (RoR2)

1. Соберите DLL:

```bash
dotnet build RoR2/source/ScienceKit/ScienceKit.csproj -c Release
```

2. Скопируйте `ScienceKit.dll` в папку плагинов BepInEx игры `Risk of Rain 2`:
- обычно: `.../Risk of Rain 2/BepInEx/plugins/`

3. Запустите игру.

Плагин пишет статистику в папку `Statistics` внутри `Application.persistentDataPath` игры.

## Важные замечания

- Скрипты `data_joining.py` и `EmotionAggregator` используют фиксированную дату старта записи эмоций (`23-05-09-04-54-20`). При другом эксперименте это значение нужно поменять в коде.
- В проекте есть как уже готовые данные (`DATASET.csv`), так и скрипты полного пайплайна.
