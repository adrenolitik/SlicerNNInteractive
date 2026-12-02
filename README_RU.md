[![alt text](/adrenolitik/SlicerNNInteractive/raw/main/img/header_image.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/header_image.png)

# `SlicerNNInteractive`: nnInteractive встречается с 3D Slicer

Этот репозиторий делает [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive) доступным в [3D Slicer](https://www.slicer.org/). nnInteractive — это фреймворк глубокого обучения для интерактивной сегментации 3D-изображений, позволяющий быстро выполнять воксельную сегментацию с использованием подсказок в виде точек, рисунков, ограничивающих рамок и лассо. Подробнее о nnInteractive можно прочитать в [статье на ArXiv](https://arxiv.org/abs/2503.08373) или в оригинальном [репозитории GitHub](https://github.com/MIC-DKFZ/nnInteractive). 3D Slicer — это бесплатный просмотрщик медицинских изображений с открытым исходным кодом, его можно скачать [здесь](https://download.slicer.org/).

[![arXiv](https://camo.githubusercontent.com/bcb9c71f6cde0b238c3c4455fe4d08952082345425901ebb33a757c5420bacc8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f61725869762d323530342e30373939312d6233316231622e737667)](https://arxiv.org/abs/2504.07991)

[![](/adrenolitik/SlicerNNInteractive/raw/main/img/segmentation_result.jpg)](/adrenolitik/SlicerNNInteractive/blob/main/img/segmentation_result.jpg)

## Видео-уроки

### nnInteractive

nnInteractiveSlicerDemoVideo.mp4

### nnInteractive Agent

nninteractive-agent-ct-demo.mp4

## Содержание

- Режимы вычислений
- Установка
  - Установка расширения в 3D Slicer
  - Первый запуск: выбор компонентов для установки
  - Обновление или смена установленного бэкенда
  - Запуск официального сервера (удалённый режим)
- Использование
  - Редактирование существующего сегмента
  - Горячие клавиши
- Распространённые проблемы
- Тестирование
- Участие в разработке
- Разработка
- Цитирование
- Лицензия
- Благодарности

## Режимы вычислений

Это расширение ориентировано на **nnInteractive v2** и напрямую управляет официальным кодом вывода [`nnInteractive`](https://github.com/MIC-DKFZ/nnInteractive) — оно больше не поставляется с собственным сервером. Восходящий репозиторий теперь разбит на два pip-пакета, использующих общее пространство имён `nnInteractive`:

- **`nninteractive-client`** — лёгкий **без-torch** удалённый клиент (только `numpy` / `httpx` / `blosc2`). Этого достаточно для работы Slicer в удалённом режиме.
- **`nnInteractive`** — **полный** стек локального вывода + сервер (PyTorch, nnU-Net, …). Он зависит от `nninteractive-client`, поэтому полная установка включает и клиент.

Соответственно, вывод можно запускать двумя способами:

- **Локальный режим** — вывод выполняется **в процессе Python Slicer** через полный пакет `nnInteractive`. Отдельный сервер не нужен, но Python Slicer должен иметь полный стек nnInteractive + PyTorch, поэтому требуется машина с (желательно NVIDIA) GPU. Рекомендуется 10 ГБ VRAM; для маленьких объектов работает с <6 ГБ. CPU поддерживается, но медленно.
- **Удалённый режим** — Slicer работает как **лёгкий клиент** (только `nninteractive-client`, без PyTorch), который общается с `nninteractive-server`, запущенным на GPU-машине (может быть тем же компьютером).

При первом открытии модуля появляется диалог, спрашивающий **что установить** (см. Первый запуск). Установки всегда явные — они происходят только из этого диалога или кнопки `Reinstall / Update nnInteractive` на вкладке `Configuration`, никогда не в фоне. Установка **только клиента** оставляет Slicer без PyTorch и отключает локальный режим; **полная** установка включает и локальный, и удалённый режим, и вы можете переключаться между ними в любой момент переключателем на вкладке `Configuration` (переключение не запускает установку).

## Установка

### Установка расширения в 3D Slicer

1. [Скачайте и установите последнюю версию **3D Slicer**](https://slicer.readthedocs.io/en/latest/user_guide/getting_started.html#installing-3d-slicer).
2. [Установите расширение **nnInteractive**](https://slicer.readthedocs.io/en/latest/user_guide/extensions_manager.html#install-extensions) через менеджер расширений. (Для разработки без менеджера расширений см. Разработка.)

### Первый запуск: выбор компонентов для установки

При первом открытии модуля `nnInteractive` появляется диалог, спрашивающий **что установить** в Python Slicer. Ничего не устанавливается до вашего выбора, и ничего никогда не устанавливается лениво в фоне:

- **Полный (локальный + удалённый)** → устанавливает полный пакет **`nnInteractive`** (nnU-Net + код модели) **и PyTorch**. Это включает **оба** режима: локальный и удалённый. Выберите модель на вкладке `Configuration` — выпадающий список заполняется из манифеста доступных моделей — и при первой локальной сегментации её веса скачиваются автоматически с [Hugging Face](https://huggingface.co/MIC-DKFZ/nnInteractive).
- **Только клиент (удалённый)** → устанавливает только torch-free пакет **`nninteractive-client`** (его стек `httpx` / `blosc2` / `numpy`, а также `scikit-image`, который установщик добавляет явно для инструмента лассо). **Без PyTorch.** Локальный режим остаётся отключённым; введите URL сервера (и API-ключ, если есть) на вкладке `Configuration`.

После установки нажмите `Initialize` в верхней части вкладки `nnInteractive Prompts` — это загрузит модель (Full/Local) или подключится к серверу (Remote). Если закрыть диалог без выбора, ничего не установится, диалог появится снова при следующем открытии Slicer, а `Initialize` попросит сначала установить.

> **Примечание**
>
> Расширение устанавливает только `nnInteractive` / `nninteractive-client` **версий от v2.5.1 и ниже v3.0.0** — нижняя граница — самая старая версия, API которой нацелено это расширение, а верхняя граница защищает от будущих изменений API.

**PyTorch (полные установки).** Полная установка автоматически подтягивает PyTorch (и `torchvision`), предпочитая **расширение PyTorch** Slicer (`PyTorchUtils`): оно выбирает сборку torch, соответствующую вашему драйверу GPU, через [light-the-torch](https://github.com/Slicer/light-the-torch) на любой платформе. Расширение PyTorch устанавливается автоматически, если отсутствует, что может потребовать **одной перезагрузки Slicer** — после перезагрузки установка nnInteractive продолжится автоматически. Без расширения PyTorch (например, в офлайне) установка падает на обычный pip: на **Windows** она тянет из индекса CUDA-колес PyTorch (`https://download.pytorch.org/whl/cu126`), потому что колесо PyPI по умолчанию — **только CPU**; на **Linux** колесо по умолчанию уже включает CUDA. Если вам нужна **другая** сборка PyTorch — версия CUDA для старого драйвера GPU или закреплённая версия torch — установите её сами из **Python Console** Slicer (`View ▸ Python Console`), затем перезапустите Slicer и снова нажмите `Initialize`. **`torchvision` жёстко привязана к версии `torch`, поэтому всегда меняйте их вместе в одной команде** — оставшийся несовпадающий `torchvision` не загрузится и уронит весь бэкенд. Сначала удалите существующий torch **и** torchvision, чтобы pip действительно их заменил:

```
# Windows — (пере)установка стандартных CUDA 12.6 GPU-колёс
slicer.util.pip_uninstall("torch torchvision")
slicer.util.pip_install("torch torchvision --index-url https://download.pytorch.org/whl/cu126")
```

```
# Старый GPU / драйвер — закрепить пару torch + torchvision и CUDA-сборку
slicer.util.pip_uninstall("torch torchvision")
slicer.util.pip_install("torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128 --force-reinstall")
```

Выбирайте тег `cuXXX`, соответствующий вашему драйверу (например, `cu121`/`cu118` для старых драйверов), и пару `torch`/`torchvision`, выпущенных вместе (например, torch `2.8.0` ↔ torchvision `0.23.0`); см. [матрицу установки PyTorch](https://pytorch.org/get-started/locally/) и [таблицу совместимости torch ↔ torchvision](https://github.com/pytorch/vision#installation) для правильного сочетания. `--force-reinstall` заставляет pip заменить упрямое колесо, даже если версия уже кажется присутствующей. Если `slicer.util` не определён в консоли, сначала выполните `import slicer.util`.

### Обновление или смена установленного бэкенда

Вкладка `Configuration` показывает, что установлено, и актуально ли это — **«✓ nnInteractive is up to date»** (зелёный), **«⟳ nnInteractive update available»** (оранжевый), или **«⚠ nnInteractive is outdated»** (красный), когда установленный бэкенд ниже минимально поддерживаемой версии (`2.5.1`; старые релизы не имеют API, на которых опирается это расширение, поэтому обновление предлагается автоматически при запуске), проверка происходит автоматически против PyPI при старте. Чтобы обновить до последней версии (всё ещё ограниченной ниже v3.0.0), или переключиться между **Полным** и **Только клиент**, нажмите **`Reinstall / Update nnInteractive`** и выберите вариант. Это — и диалог первого запуска — единственные действия, устанавливающие или обновляющие пакеты. Переустановка сначала удаляет существующие пакеты `nnInteractive` / `nninteractive-client` (их общие зависимости, напр. PyTorch, остаются на месте), поэтому переключение на **Только клиент** чисто удаляет локальную поддержку.

### Обновление самого плагина

Расширение пересобирается ночью из `main` и публикуется в менеджере расширений Slicer, но Slicer не уведомляет пользователей о новой сборке. Плагин поэтому проверяет при запуске, опубликована ли новая сборка для вашей версии Slicer (через менеджер расширений Slicer). Если да, на вкладке `Configuration` появляется **«⟳ nnInteractive plugin update available»** и разовый попап (показывается один раз на версию) предлагает открыть менеджер расширений. Для обновления откройте **Extensions Manager → Manage Extensions**, обновите **nnInteractive**, затем перезапустите Slicer.

### Запуск официального сервера (Удалённый режим)

На GPU-машине установите полный пакет — сервер входит в него, отдельного `[server]` extra не существует — и запустите его. Сервер скачивает модель по имени при первом использовании:

```
pip install nnInteractive

nninteractive-server \
    --model nnInteractive_v1.0 \
    --host 0.0.0.0 --port 1527 \
    --api-key "$(openssl rand -hex 32)"
```

Список или предзагрузка моделей — `nninteractive-available-models` и `nninteractive-download-model`. Полезные флаги сервера: `--device cuda:0`, `--no-torch-compile`, `--max-sessions N`, `--idle-timeout-seconds`. Подробности см. в официальном [SERVER_CLIENT.md](https://github.com/MIC-DKFZ/nnInteractive/blob/master/SERVER_CLIENT.md) (аутентификация, SSH-туннели, многопользовательское развёртывание).

#### …или запуск сервера в Docker

Если не хотите ничего устанавливать на GPU-машину, сервер также публикуется как Docker-образ с моделью **запечённой внутри** (требуется GPU-хост с NVIDIA Container Toolkit):

```
docker run --gpus all -p 1527:1527 \
    -e NN_INTERACTIVE_API_KEY="$(openssl rand -hex 32)" \
    ghcr.io/mic-dkfz/nninteractive-server:latest
```

Также доступен тег `lite`, если предпочитаете смонтировать свою папку с чекпоинтами в `/model`. См. вышестоящий [DOCKER.md](https://github.com/MIC-DKFZ/nnInteractive/blob/master/nnInteractive/inference/server/DOCKER.md) для обоих вариантов и настройки.

На вкладке `Configuration` в Slicer задайте URL сервера — напр. `http://remote_host_name:1527`, или `http://localhost:1527`, если сервер на той же машине — и API-ключ. Можно нажать `Test connection` для проверки URL и ключа перед загрузкой изображения — оно подключится, проверит учётные данные и отключится, не требуя загруженного изображения. Затем нажмите `Initialize` в верхней части вкладки `nnInteractive Prompts`.

## Использование

После завершения установки выше можно пользоваться `SlicerNNInteractive` так:

1. Если ещё не сделали, загрузите изображение (например, перетащив файл в Slicer).
2. Нажмите `Initialize` в верхней части вкладки `nnInteractive Prompts`. Это обязательно перед любой подсказкой: загружает модель (Local) или подключается к серверу (Remote) и загружает текущее изображение, чтобы первая подсказка работала быстро. Это может занять время (локальная модель может сделать прогрев `torch.compile`; удалённая сессия должна загрузить изображение). Инструменты взаимодействия остаются отключенными до конца инициализации, кнопка показывает `Uninitialize`, когда сессия активна. Нажатие снова — или смена сервера, API-ключа, модели или любой локальной настройки — деинициализирует, придётся инициализировать снова. Включаются только типы подсказок, поддерживаемые загруженной моделью.
3. Нажмите одну из кнопок Interaction Tool на вкладке Interactive Prompts (точка, ограничивающая рамка, рисунок, или лассо) и поставьте подсказку на изображении. Должна получиться сегментация.
4. Нажмите кнопку `Show 3D` в разделе Segment Editor (под разделом prompts) для просмотра результатов сегментации в 3D.
5. При необходимости скорректируйте полученную сегментацию положительными и отрицательными подсказками (переключение кнопками Positive/Negative). Отменить последнее взаимодействие — `Ctrl+Z`. Кнопки `Undo` и `Redo` Segment Editor также отменяют и повторяют каждое предсказание, как штрих кисти; следующая подсказка продолжит с восстановленного сегмента.

   a) Альтернативно, можно сбросить текущий сегмент кнопкой «Reset segment button».
6. Новый сегмент — кнопкой «Next segment» или «+ Add» в Segment Editor. Можно всегда вернуться к предыдущим сегментам, выбрав их в Segment Editor. Для полного удаления выбранного сегмента — кнопку delete (`Remove`) Segment Editor или клавишу `Del`.

### Редактирование существующего сегмента

Можно редактировать существующую сегментацию (полученную этим плагином или иным образом, напр. загрузкой файла сегментации), выбрав сегмент в Segment Editor. Подсказки всегда применяются к выбранному сегменту.

### Маскирование (порог / редактируемая область)

Результаты nnInteractive уважают настройки `Masking` раздела Segment Editor так же, как Paint и другие эффекты. Если задан `Editable intensity range` (например, порог), или выбрана `Editable area`, отличная от `Everywhere`, предсказание меняет сегмент только там, где разрешено редактирование. Положительная подсказка добавляет воксели только до границы маски, отрицательная удаляет воксели только внутри маски. Вне маски сегмент остаётся как был. Пока маскирование активно, под кнопками типа подсказки появляется оранжевая заметка «Masking active: ...».

### Горячие клавиши

У большинства кнопок на вкладке `nnInteractive Prompts` есть горячая клавиша, показанная в скобках в названии кнопки (например, `Bounding Box (B)`). Полный список:

| Клавиша | Действие |
|---|---|
| `P` | Инструмент точка |
| `B` | Инструмент ограничивающая рамка |
| `S` | Инструмент рисунок |
| `L` | Инструмент лассо |
| `T` | Переключение типа подсказки (положительная / отрицательная) |
| `E` | Следующий сегмент |
| `R` | Сброс сегмента (очистка выбранного сегмента) |
| `V` | Переключение видимости текущего сегмента |
| `Del` | Удаление выбранного сегмента |
| `Ctrl+Z` | Отмена последнего взаимодействия |

`V`, `Del` и `Ctrl+Z` не имеют отдельных кнопок. `V` подсказывается маленькой строкой внизу вкладки `nnInteractive Prompts`; остальные два перечислены только здесь.

### nnInteractive Agent: сегментация по текстовому запросу

Модуль `nnInteractive Agent` (категория `Segmentation`) позволяет ИИ-агенту выполнять подсказки: опишите, что сегментировать простым текстом («сегментируй каждое ребро отдельно»), и агент (Claude Code или Codex) ставит подсказки nnInteractive, проверяет результат и корректирует. Модуль — фронтенд Slicer для [веб-демки nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent), используемой вместо её браузерной страницы.

**Данные, отправляемые в LLM:** агент отправляет рендеры изображения (срезы и 3D-виды), размер, шаг и статистику интенсивностей, вычисленные из вокселей числа, имя тома, имена и заметки объектов, и ваши сообщения своему LLM: Anthropic (Claude), OpenAI (Codex), или настроенный вами сервер модели. Не используйте с данными пациентов, если не разрешено передавать их провайдеру LLM, или не запускаете открытую модель на своём сервере. Перед первым сообщением к каждому провайдеру LLM модуль показывает это уведомление (можно отключить `Don't show this again`).

1. На вкладке `Configuration` выберите, где запускается сервер агента:
   - `Internal server` (по умолчанию): Slicer устанавливает `nninteractive-agent` в своё Python-окружение при первом использовании и запускает сервер на этом компьютере. Устанавливается версия `nninteractive-agent`, с которой тестировался модуль; раздел `nninteractive-agent version` показывает установленную версию и устанавливает рекомендованную, последнюю (новейший коммит master), или другое pip-требование напр. локальный checkout. Выберите LLM агента. Подписка (Claude, или ChatGPT для Codex) должна быть залогинилась на этом компьютере раз: выполните `claude`, или `codex login`, в терминале. Также выберите, где работает nnInteractive: на этом компьютере (нужен NVIDIA GPU и расширение NNUNet для установки PyTorch), или на `nninteractive-server`. Вывод сервера показывается во вкладке. Slicer останавливает сервер при выходе.
   - `Remote server`: запустите `nninteractive-agent-web` сами, на этом компьютере или GPU-машине (см. README nnInteractive Agent), и вставьте ссылку, которую он печатает (`http://127.0.0.1:8443/?key=...`), или его адрес и пароль.
2. На вкладке `Agent` выберите том и нажмите `Send to agent` (отправка сообщения без изображения предложит сначала отправить выбранный том). Это подключается и при необходимости запускает внутренний сервер. Первый запуск сервера занимает время: он скачивает веса nnInteractive.
3. Введите запрос и нажмите Enter (Shift+Enter — новая строка). С отключённой `Enter sends message` на вкладке `Configuration`, Ctrl+Enter или кнопка `Send` отправляют, Enter — новая строка. Диалог, включая изображения, на которые смотрел агент, появляется в модуле. Закреплённые объекты появляются в сегментации `<volume> agent`, а объект в работе с его подсказками — в `<volume> agent work`. Чтобы записать в другие сегментации, выберите их в `Segmentation` (и `Working segmentation` на вкладке `Configuration`) (`(create new)` создаёт новую; предыдущая сохраняет сегменты, но больше не обновляется). `Insert` указывает агенту места: добавляет позицию перекрёстка (Shift + движение мыши) в сообщение, или ссылку на список точек, линию, кривую или ROI, напр. `[markups F]`. При отправке сообщения ссылка заменяется текущими координатами узла: воксельная позиция на точку, или воксельный бокс для ROI.

Сегментация зеркалит серверную: правки в Slicer не отправляются обратно агенту сами по себе. Чтобы агент отредактировал или обсудил сегментацию, такую как исправленную вами или от другого инструмента, выберите её в `Segmentation` и нажмите её `Send to agent`: её сегменты заменят объекты агента (из меню кнопки: только сегменты, которых нет у агента, добавляются). Это работает и до подключения: выбор сегментации выбирает том, на котором она сделана, и если агент ещё не работает с этим томом, том отправляется первым, потом сегментация. При перекрытии сегментов выигрывает более поздний в списке. Нужен сервер с загрузкой сегментации (nninteractive-agent с `POST /api/objects`). Модуль запоминает сессию сервера, так что переподключение продолжает диалог; `End session` освобождает место nnInteractive на сервере.

## Распространённые проблемы

- При перезапуске удалённого сервера или таймауте сессии расширение показывает сообщение «session expired» — нажмите `Initialize` в верхней части вкладки `nnInteractive Prompts` для переподключения; текущая сегментация сохраняется и автоматически повторно засеивается.
- **Лассо падает с `No module named 'skimage'`.** nnInteractive / `nninteractive-client` 2.5+ больше не тянут `scikit-image`, нужен для лассо, поэтому окружение, установленное или обновлённое вне плагина, может его не иметь. Лечение: нажмите `Reinstall / Update nnInteractive` на вкладке `Configuration` (установит явно), или выполните `slicer.util.pip_install("scikit-image")` в Python Console Slicer.
- **GPU не обнаружен / работает на CPU (Локальный режим).** Если после `Initialize` под кнопкой появляется красное предупреждение, что nnInteractive работает на CPU, PyTorch не нашёл пригодный CUDA GPU. Локальный вывод падает на CPU, что **очень медленно**. Обычно это значит: либо нет совместимого GPU, либо установленная сборка PyTorch не подходит под ваш GPU (частый случай — установилось **CPU-only** колесо PyTorch). Установите подходящую CUDA-сборку PyTorch как описано в разделе PyTorch (полные установки), перезапустите Slicer и снова нажмите `Initialize`. Чтобы проверить, что видит PyTorch, выполните в Python Console Slicer (`View ▸ Python Console`): `import torch; print(torch.cuda.is_available(), torch.version.cuda)`.
- **`CUDNN_STATUS_SUBLIBRARY_VERSION_MISMATCH` (или ошибка символа `cublasLt`) на первой подсказке.** Происходит на машинах, где уже стоит **системный cuDNN/CUDA** (напр. пакет `libcudnn9-*` apt, или CUDA toolkit под `/usr/local/cuda*`) **другой версии**, чем в поставляемом с PyTorch. cuDNN Slicer загружает некоторые под-библиотеки движка по голым именам в рантайме; когда его встроенное колесо пропускает одну (новые сборки PyTorch так делают), загрузчик подхватывает несовпадающую системную копию и смешивает версии cuDNN в одном процессе, что ломает вывод. Ваш системный cuDNN не сломан — две версии просто не могут сосуществовать, и вам **не нужно** трогать системный CUDA/cuDNN. Выберите одно:
  - **Используйте подходящий PyTorch внутри Slicer** (рекомендуется). В Python Console Slicer (`View ▸ Python Console`) выполните `slicer.util.pip_install("torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu129 --force-reinstall")` (подстройте CUDA-суффикс под драйвер), затем перезапустите Slicer. Этот torch включает cuDNN, не конфликтующий.
  - **Запускайте вывод удалённо.** Переключитесь на `Remote` режим на вкладке Configuration — локальный CUDA вообще не загружается.
  - Только если системный cuDNN не нужен для других инструментов, удалите/перенесите его (напр. `sudo apt remove libcudnn9-cuda-12`).

## Тестирование

`SlicerNNInteractiveSegmentationTest` — набор регрессионных тестов, проверяющих вывод `SlicerNNInteractive`. Для каждого типа взаимодействия обрабатывается набор тест-кейсов через расширение и сравниваются полученные сегментации с референсными. Все тесты используют публично доступный том `MRBrainTumor2` из расширения `Sample Data`. Тесты по умолчанию идут против **локальной** nnInteractive-сессии (сервер не нужен); задайте `SLICER_NNI_TEST_SERVER_URL` для теста против запущенного сервера.

Как запустить тест из Slicer:

1. Убедитесь, что `Developer Mode` включён в Slicer (`Edit > Application Settings > Developer`, галочка `Enable developer mode`).
2. Запустите Slicer и (опционально) загрузите модуль `SlicerNNInteractive` через Extension Wizard. Для локального теста убедитесь, что установлен бэкенд **Full** (PyTorch + `nnInteractive`), напр. через диалог первого запуска или кнопку `Reinstall / Update nnInteractive`.
3. Откройте модуль `Self Tests`, выберите `SlicerNNInteractive`, нажмите `Reload and Test`. Сообщение «All SlicerNNInteractive segmentation tests passed» появится в Python Console, если всё совпало со сохранёнными референсами.

Референсные выходы хранятся в `slicer_plugin/SlicerNNInteractive/Testing/Data/` (сжатые NIfTI). Обычно их не нужно перегенерировать. Если нужно (напр. после намеренного изменения поведения), установите `SLICER_NNI_GENERATE_TEST_MASK=1` перед запуском Slicer, запустите тест раз, вручную проверьте новые маски, затем запустите без переменной — тест сравнит с замороженными референсами.

## Участие в разработке

Подробнее о том, как внести вклад в этот репозиторий, [здесь](/adrenolitik/SlicerNNInteractive/blob/main/CONTRIBUTING.md), с учётом [кода поведения](/adrenolitik/SlicerNNInteractive/blob/main/CODE_OF_CONDUCT.md).

## Разработка

Для разработки `SlicerNNInteractive` можно установить напрямую из GitHub, без менеджера расширений 3D Slicer.

1. `git clone git@github.com:adrenolitik/SlicerNNInteractive.git` (или скачайте текущий проект как `.zip` с GitHub).
2. Включите developer mode (Extension Wizard доступен только в developer mode): `Edit` > `Application Settings` > `Developer`, поставьте галочку `Enable developer mode`, перезапустите 3D Slicer по запросу.
3. Откройте 3D Slicer и нажмите меню Module в левом верхнем углу окна: [![Slicer dropdown menu](/adrenolitik/SlicerNNInteractive/raw/main/img/dropdown.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/dropdown.png)
4. Перейдите в `Developer Tools` > `Extension Wizard`.
5. Нажмите `Select Extension`.
6. Найдите папку `SlicerNNInteractive` из шага 1 и выберите папку `slicer_plugin`.
7. Снова откройте меню Module и перейдите в `Segmentation` > `nnInteractive`. Должен получиться вид: [![First view of the Slicer extension](/adrenolitik/SlicerNNInteractive/raw/main/img/plugin_first_sight.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/plugin_first_sight.png) а) Если хотите `nnInteractive` в верхнем меню (как на картинке), зайдите в `Edit` > `Application Settings` > `Modules` и перетащите `nnInteractive` из списка `Modules:` в `Favorite Modules:`.

## Цитирование

При использовании `SlicerNNInteractive` просьба цитировать:

1. Оригинальную статью `nnInteractive`:

   > Isensee, F.*, Rokuss, M.*, Krämer, L.*, Dinkelacker, S., Ravindran, A., Stritzke, F., Hamm, B., Wald, T., Langenberg, M., Ulrich, C., Deissler, J., Floca, R., & Maier-Hein, K. (2025). nnInteractive: Redefining 3D Promptable Segmentation. [https://arxiv.org/abs/2503.08373](https://arxiv.org/abs/2503.08373)
   > *: равный вклад

   [![arXiv](https://camo.githubusercontent.com/190167eba576a7d223c82ba408818aa9ec334e48f5e4123fed081db8f09eafc9/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f61725869762d323530332e30383337332d6233316231622e737667)](https://arxiv.org/abs/2503.08373)

2. Статью `SlicerNNInteractive`:

   > de Vente, C., Venkadesh, K.V., van Ginneken, B., Sánchez, C.I. (2025). nnInteractiveSlicer: A 3D Slicer extension for nnInteractive. [https://arxiv.org/abs/2504.07991](https://arxiv.org/abs/2504.07991)

   [![arXiv](https://camo.githubusercontent.com/bcb9c71f6cde0b238c3c4455fe4d08952082345425901ebb33a757c5420bacc8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f61725869762d323530342e30373939312d6233316231622e737667)](https://arxiv.org/abs/2504.07991)

3. При использовании модуля `nnInteractive Agent` также просьба цитировать его технический отчёт:

   > Isensee, F., Harsy, C. U., Rokuss, M., Hamm, B., Vollmuth, P., & Maier-Hein, K. H. (2026). nnInteractive Agent: General-Purpose AI Agents as 3D Image Annotators. [https://arxiv.org/abs/2610.31080](https://arxiv.org/abs/2610.31080)

   [![arXiv](https://camo.githubusercontent.com/639c7af3a7dde489f209fb232e73f046c4db745291d65eb991fc90e2ce179fe2/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f61725869762d323631302e33313038302d6233316231622e737667)](https://arxiv.org/abs/2610.31080)

## Лицензия

Этот репозиторий доступен под лицензией Apache-2.0 (см. [здесь](/adrenolitik/SlicerNNInteractive/blob/main/LICENSE)).

Важно

Веса моделей, скачиваемые при запуске nnInteractive, доступны под лицензией `Creative Commons Attribution Non Commercial Share Alike 4.0`, как описано в оригинальном репозитории nnInteractive [здесь](https://github.com/MIC-DKFZ/nnInteractive/tree/master?tab=readme-ov-file#license).

## Благодарности

Это расширение привозит [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive) в 3D Slicer. nnInteractive разрабатывается в Немецком центре исследований рака (DKFZ) и [Helmholtz Imaging](https://www.helmholtz-imaging.de/), которые также вносят вклад и помогают поддерживать это расширение Slicer.

[![German Cancer Research Center (DKFZ)](/adrenolitik/SlicerNNInteractive/raw/main/img/DKFZ_Logo.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/DKFZ_Logo.png) [![Helmholtz Imaging](/adrenolitik/SlicerNNInteractive/raw/main/img/HI_Logo.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/HI_Logo.png)

[![Quantitative Healthcare Analysis (qurAI) Group](/adrenolitik/SlicerNNInteractive/raw/main/img/QurAI_Logo.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/QurAI_Logo.png) [![University of Amsterdam](/adrenolitik/SlicerNNInteractive/raw/main/img/UvA_Logo_Wide.png)](/adrenolitik/SlicerNNInteractive/blob/main/img/UvA_Logo_Wide.png)

## Файлы

[img/](https://github.com/adrenolitik/SlicerNNInteractive/tree/main/img), [slicer\_plugin/](https://github.com/adrenolitik/SlicerNNInteractive/tree/main/slicer_plugin), [.gitignore](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/.gitignore), [CMakeLists.txt](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/CMakeLists.txt), [CODE\_OF\_CONDUCT.md](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/CODE_OF_CONDUCT.md), [CONTRIBUTING.md](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/CONTRIBUTING.md), [LICENSE](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/LICENSE), [README.md](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/README.md), [README_RU.md](https://github.com/adrenolitik/SlicerNNInteractive/blob/main/README_RU.md)