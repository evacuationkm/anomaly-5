# Аномалия-5: карта архитектуры и план перехода на новую архитектуру

Репозиторий: https://github.com/evacuationkm/anomaly-5
Рабочая копия: `D:\anomaly-5-project` (Git Bash: `/d/anomaly-5-project`).

Актуализация 4 декабря 2026: Фаза 0 вошла в `origin/refactor-fix` (`cb7f569`) и влита в `main` через PR #3 (`dd74acc`). Десктопной Electron-обёртки в git нет.

---

## 1. Что сейчас в проекте

Это браузерный 3D-хоррор на **Three.js r128**, подключённом с CDN. **Сборки нет**: ни `package.json`, ни Vite, ни папки `src/`. Вся игра лежит в одном файле `game/index.html`, рядом с ним два маленьких скрипта. Страница открывается напрямую или через любой статический сервер.

> Первый README (01.10.2026) описывал стек «Three.js + Vite 5 + lil-gui» и структуру `src/core`, `src/player`, `src/world`… **В репозитории этого нет.** Это была задуманная, но так и не сделанная архитектура; её можно взять за основу целевой. Актуальный README соответствует коду, который лежит в репозитории сейчас.

### Ветки
| Ветка | Коммит | Что это |
|---|---|---|
| `main` | `dd74acc` (PR #3) | Актуальная игра, включая Фазу 0. Содержимое совпадает с `refactor-fix` |
| `refactor-fix` | `cb7f569` | Фаза 0: видео за окном, полоска здоровья, пауза на второй новости |
| `working-v1` | `3b58d59` «chore: стабильная версия перед рефакторингом» | Боковая ветка от `e2f58e5`. `game/index.html` в ней **побайтно совпадает** с `a6fe23d` (точка до новостей и оптимизаций). Разница с той точкой — файл `game/view_window.jpg` (473 КБ) |

Вывод: **самого рефакторинга в git нет**. Есть только точка «перед рефакторингом». Новую архитектуру нужно спроектировать с нуля, и план ниже как раз об этом.

### Карта текущего кода (`game/index.html`, 1820 строк, ~128 КБ)
| Блок | Строки | Размер | Содержимое |
|---|---|---|---|
| CSS | 7–100 | ~11 КБ | Все стили: HUD, субтитры, мобильные кнопки, оверлеи новостей |
| HTML-разметка | 102–216 | ~6 КБ | 2 canvas (`c-act1`, `c-act2`), UI обоих актов, аудио, оверлеи `videoOverlay`/`videoOverlay2`, мобильный D-pad, кодовая панель |
| **Общий JS** | 218–420 | ~9 КБ | `isMobile`, Web Audio (генеративные звуки, эмбиент), мобильные кнопки, свайп-обзор, кнопка старта, пропуск первой новости |
| **Акт 1 (Three.js)**, IIFE | 421–1282 | ~65 КБ | Процедурные текстуры (~170 строк), материалы, сцена/свет, игрок, `buildApartment`/`buildCity` (мобильная и десктопная версии)/`buildForest`, сюжет (`flags`, `gameState`, `STATE`), взаимодействия (`switch` по типу объекта), минимапа, цикл `act1Loop` |
| **Акт 2 (raycaster на 2D canvas)**, в глобальной области | 1285–1747 | ~31 КБ | `startAct2`, `initAct2Game`, `state`, карты, монстр, фонарик, кассеты, кодовая панель, свой цикл `loop` |
| Печать текста экстренного выпуска, IIFE | 1748–1814 | ~2,5 КБ | `window.startNewsTyping` / `stopNewsTyping` |
| `game/news2.js` | 31 строка | 2 КБ | Вторая новость `window.startNews2` |
| `game/window_video.js` | 47 строк | 1,7 КБ | Видео дождя за окном `window.initWindowVideo`, запускается через `setTimeout(…, 2000)` |

### Как части связаны между собой
- **Общая шина `window.*`.** Части общаются через глобальные свойства: `window.startGameAct1`, `window.tryInteractAct1`, `window.lookAct1/lookAct2`, `window.act1Loop`, `window.worldGroup`, `window._crackMesh`, `window._doorPivot`, `window._stopPos`, `window._hintActive`, `window.onVideoEnd`, `window.startNewsTyping`, `window.startNews2`, `window.initWindowVideo`, `window.onNews2Start/onNews2End` (добавлены в Фазе 0). Всего около 20 штук, имена вразнобой (`_xxx` и без подчёркивания).
- **Общие глобальные переменные:** `isMobile` (встречается 52 раза), `audioCtx`, `globalKeys`, `act1Active`, `act2State` (мост из Акта 2 в мобильное управление).
- **Прямые обращения к DOM:** 57 вызовов `getElementById` по строковым id. 12 inline-обработчиков `onclick="pressKey(...)"` в разметке требуют, чтобы функции лежали в `window`.
- **Ассеты разложены в двух местах:** в `game/` лежат `rain.mp3` и `instructions*.wav`, а в корне репозитория `news.mp4`, `news1.mp3`, `news2.mp3`, `wind1.mp4`, `news.gif`, на них ссылаются через `../`.

### Слои на схеме (как есть)
```
index.html (всё в одном файле)
 ├─ CSS (встроенный)
 ├─ HTML (UI Акта 1 + UI Акта 2 + оверлеи)
 ├─ Общий JS: звук, ввод, мобильное управление, старт  ──window.*──┐
 ├─ Акт 1 IIFE: движок Three.js + мир + сюжет + UI                │
 ├─ Акт 2 (глобально): raycaster + сюжет + UI                     │
 └─ Новости (IIFE)                                                 │
news2.js ───────── window.startNews2 / onNews2Start/End ───────────┤
window_video.js ── window.worldGroup, setTimeout 2000 ─────────────┘
CDN: three.js r128
```

### Болевые точки
1. **Один файл на 1800+ строк.** Акт 1 занимает ~65 КБ. Логика движка, мира, сюжета и UI перемешана.
2. **Связь через `window` без контракта.** Внешние скрипты не видят состояние Акта 1: `news2.js` обращался к `gameState`/`flags`, закрытым внутри IIFE, и молча ничего не делал (исправлено в Фазе 0).
3. **Побочные эффекты по таймеру.** `window_video.js` применяет видео через 2 секунды после загрузки, а `startGameAct1()` пересобирает квартиру и стирает его (исправлено в Фазе 0).
4. **Дублирование мобильной и десктопной версий** города внутри `buildCity` (строки ~822 и ~868), плюс 52 проверки `isMobile` по всему коду.
5. **Сюжет зашит в код взаимодействий:** большой `switch` в `window.tryInteractAct1` и условия на `flags.*`. Тексты субтитров лежат прямо в логике.
6. **Ассеты в двух местах**, один не используется (`news.gif` не упоминается ни в одном html/js ни в одном коммите).
7. **Нет тестов, линтера и сборки.** Ошибки вроде несуществующей `updateHealthUI` находились только вручную.
8. **README не соответствует коду** (Vite/src).

---

## 2. Найденные баги и Фаза 0 (исправлено и влито в `main`)

| # | Проблема | Где | Доказательство | Исправление (коммит `cb7f569`) |
|---|---|---|---|---|
| 1 | Загрузка несуществующего `game/view_window.jpg` | `game/index.html`, `buildApartment` | В логах сервера `GET /game/view_window.jpg 404`, в консоли ошибка. Файл есть только в `working-v1` | Удалены `TextureLoader` и `loader.load('view_window.jpg')`. За окном и так показывается видео `wind1.mp4` |
| 2 | Видео дождя за окном пропадает после «Начать игру» | `buildApartment()` + `window_video.js` | Headless Chrome: до старта `isVideoTexture=true`, после старта `false`. Причина: `startGameAct1()` вызывает `buildApartment()` → `clearWorld()` | В конце `buildApartment()` добавлен вызов `window.initWindowVideo()`. После исправления `true` и до старта, и после |
| 3 | `updateHealthUI is not defined` | `updateEvents`, сцена в лесу | ESLint `no-undef`: функция вызывается дважды, но нигде не определена. В лесу ошибка сыпалась бы каждый кадр | Добавлена `updateHealthUI()`, которая обновляет `#health-fill` и `#health-text` |
| 4 | Вторая новость не влияет на состояние игры | `game/news2.js` | `typeof gameState !== 'undefined'` всегда false, потому что `gameState`/`flags` внутри IIFE Акта 1. Игрок мог ходить под оверлеем | Добавлены хуки `window.onNews2Start` (ставит `STATE.TV`, снимает pointer lock) и `window.onNews2End` (возвращает прошлое состояние, ставит `flags.heardNews2`, возвращает pointer lock). `news2.js` вызывает их |
| 5 | Свайп-обзор срабатывал на оверлее второй новости | обработчик `touchstart` | В списке исключений был только `#videoOverlay` | Добавлено исключение `#videoOverlay2` |
| 6 | `const` внутри `case` без скобок | `case 'escapeTrench'` | ESLint `no-case-declarations` ×2 | Тело `case` обёрнуто в `{ }` |
| 7 | Разметка `videoOverlay2` стояла после `</script>` | конец `<body>` | — | Перенесена к остальным оверлеям (перед `<canvas id="c-act2">`) |

Проверено: `node --check` проходит, ESLint (recommended) чистый, в headless Chrome нет ошибок страницы и нет 404, кроме favicon. Видео на окне остаётся после старта, вторая новость открывается и закрывается.

Не трогал (это вопросы дизайна, а не баги): в ветке `working-v1` есть `view_window.jpg`. Если нужна картинка за окном вместо видео или как запасной вариант, её можно вернуть отдельным шагом. `news.gif` нигде не используется.

---

## 3. Целевая архитектура

**Стек:** Vite 5 + нативные ES-модули, без фреймворка. Three.js ставится через npm (`three@0.128.0`, та же ревизия r128, чтобы поведение не поменялось) вместо CDN. Так игра не зависит от внешнего CDN и работает офлайн. Это совпадает с тем, что обещает README.

**Принципы:**
- Разделение по **слоям**: платформа → движок → мир → сюжет → UI. Слой может зависеть только от нижних.
- Связь между частями через **явные импорты и шину событий**, а не через `window.*`.
- **Данные отдельно от кода:** тексты сюжета, флаги, настройки качества для мобильных.
- Поведение не меняется: каждый шаг только переносит код (git mv / вырезать-вставить), без переписывания логики.

### Структура папок
```
anomaly-5/
├─ index.html                 # только разметка + <script type="module" src="/src/main.js">
├─ package.json  vite.config.js  .gitignore
├─ public/
│  └─ assets/
│     ├─ audio/   rain.mp3, instructions.wav, instructions_2.wav, instructions_3.wav, news1.mp3, news2.mp3
│     └─ video/   news.mp4, wind1.mp4
├─ src/
│  ├─ main.js                 # точка входа: создаёт игру, связывает слои
│  ├─ core/
│  │  ├─ eventBus.js          # on/off/emit вместо window.*
│  │  ├─ gameLoop.js          # единый цикл (сейчас их два: act1Loop и loop)
│  │  ├─ stateMachine.js      # STATE + переходы актов
│  │  └─ device.js            # isMobile, настройки качества
│  ├─ input/
│  │  ├─ keyboard.js
│  │  ├─ pointerLock.js
│  │  └─ mobileControls.js    # D-pad, кнопки, свайпы
│  ├─ audio/
│  │  └─ audioManager.js      # initAudio, playTone, шаги, эмбиент, html-<audio>
│  ├─ render/
│  │  ├─ threeScene.js        # renderer/scene/свет
│  │  └─ textures.js          # процедурные текстуры (makeCanvas, texBeton…)
│  ├─ acts/
│  │  ├─ act1/
│  │  │  ├─ index.js          # startGameAct1, цикл акта
│  │  │  ├─ player.js         # движение, коллизии, viewmodel
│  │  │  ├─ interactions.js   # луч, interactables
│  │  │  ├─ world/
│  │  │  │  ├─ apartment.js  city.js  forest.js
│  │  │  │  └─ windowVideo.js # бывший window_video.js
│  │  │  └─ story/
│  │  │     ├─ flags.js  triggers.js
│  │  │     └─ texts.ru.js    # все субтитры
│  │  └─ act2/
│  │     ├─ index.js  raycaster.js  levels.js  monster.js  flashlight.js  keypad.js
│  ├─ cutscenes/
│  │  ├─ newsOverlay.js       # первая новость + печать текста
│  │  └─ news2Overlay.js      # бывший news2.js
│  ├─ ui/
│  │  ├─ hud.js  subtitles.js  inventory.js  minimap.js  menus.js
│  └─ styles/
│     └─ main.css
└─ tests/                     # smoke-тесты (Playwright)
```

### Правила именования
- Файлы и папки: `camelCase.js` для модулей, имена по ответственности (`audioManager.js`).
- Экспорт только именованный (`export function …`), без побочных эффектов при импорте. Исключение: `main.js`.
- Никаких новых `window.*`. Старые мосты убираются по мере переноса.
- DOM-id не переименовываем до Фазы 7, чтобы не ломать CSS и inline-обработчики.
- События шины: `act1:started`, `cutscene:news2:start`, `cutscene:news2:end`, `act:changed`.

---

## 4. План миграции по фазам

Общие правила для каждой фазы:
- Отдельная ветка от `main` (или от предыдущей фазы): `refactor/phase-N-...`.
- Только перенос кода, без изменения поведения.
- Проверка: `npm run build` проходит, `npm run lint` чистый, smoke-тест открывает игру без ошибок в консоли, ручной проход по сюжету.
- Коммит в конце фазы. Пуш и PR только по решению пользователя.

### Фаза 0. Починить то, что сломано (сделано и влито в `main`)
- **Цель:** игра без ошибок в консоли и 404.
- **Файлы:** `game/index.html`, `game/news2.js` (см. таблицу в разделе 2).
- **Риск:** низкий.
- **Проверка:** консоль браузера, вкладка Network, видео за окном после старта, вторая новость.
- **PowerShell (применить патч из архива):**
```powershell
cd D:\anomaly-5                      # путь к вашему клону
git status                            # должно быть чисто
git checkout main
git pull
git checkout -b refactor-fix
# распакуйте anomaly-5-fix.zip, например в Downloads
git apply --3way "$env:USERPROFILE\Downloads\anomaly-5-fix\anomaly-5-phase0.patch"
# либо просто скопировать файлы из архива поверх:
# Copy-Item "$env:USERPROFILE\Downloads\anomaly-5-fix\game\*" .\game\ -Force
git diff --stat
git add game/index.html game/news2.js
git commit -m "fix(phase0): 404 view_window.jpg, видео на окне после старта, updateHealthUI, связь news2 с Актом 1"
# запуск для проверки (Python или любой статический сервер):
cd game; python -m http.server 5173
# открыть http://localhost:5173
```

### Фаза 1. Инфраструктура: Vite, линтер, smoke-тест (без переноса логики)
- **Цель:** появилась сборка. `game/index.html` пока остаётся как есть и становится входной страницей Vite.
- **Файлы:** новые `package.json`, `vite.config.js`, `eslint.config.js`; `.gitignore` (добавить `node_modules/`, `dist/`); `tests/smoke.spec.js`.
- **Риск:** низкий. Пути к ассетам `../news.mp4` из `game/` при сборке Vite могут сломаться, поэтому в этой фазе ассеты не трогаем, а проверяем dev-режим.
- **Проверка:** `npm run dev` открывает игру, `npm run lint` чистый.
- **PowerShell:**
```powershell
cd D:\anomaly-5
git checkout -b refactor/phase-1-tooling refactor-fix
npm init -y
npm i -D vite eslint @eslint/js
npm i three@0.128.0          # понадобится в Фазе 3; CDN пока остаётся
# создать vite.config.js с root: '.' и appType для статики; добавить scripts dev/build/preview/lint
Add-Content .gitignore "`nnode_modules/`ndist/"
npm run dev
npm run build
git add .
git commit -m "chore(phase1): Vite, ESLint, smoke-тест"
```

### Фаза 2. Вынести CSS, разметку оверлеев и внешние скрипты
- **Цель:** убрать встроенный `<style>` и подключаемые `news2.js`/`window_video.js` из html.
- **Файлы:** `game/index.html` → стили в `src/styles/main.css`; `git mv game/news2.js src/cutscenes/news2Overlay.js`; `git mv game/window_video.js src/acts/act1/world/windowVideo.js`. Скрипты пока подключаются как обычные `<script>`, без модулей.
- **Риск:** низкий.
- **Проверка:** внешний вид не изменился (скриншоты до и после), новости и окно работают.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-2-css-scripts refactor/phase-1-tooling
mkdir src\styles, src\cutscenes, src\acts\act1\world -Force
git mv game/news2.js src/cutscenes/news2Overlay.js
git mv game/window_video.js src/acts/act1/world/windowVideo.js
# вырезать <style>…</style> из game/index.html в src/styles/main.css, подключить <link rel="stylesheet">
npm run dev
git add .; git commit -m "refactor(phase2): вынести CSS и внешние скрипты"
```

### Фаза 3. Общий слой: устройство, звук, ввод, мобильное управление
- **Цель:** вынести блок «глобальный JS» (строки ~218–420) в модули `src/core/device.js`, `src/audio/audioManager.js`, `src/input/*`.
- **Переход на ES-модули:** `isMobile`, `initAudio`, `globalKeys` экспортируются явно. Для старого кода внутри html временно остаётся `window.isMobile = isMobile` (переходный мост).
- **Three.js** переводится с CDN на `import * as THREE from 'three'` (версия 0.128.0).
- **Риск:** средний. Порядок загрузки модулей (`defer`) отличается от классических скриптов.
- **Проверка:** звук шагов и эмбиент, мобильные кнопки (эмуляция телефона в DevTools), старт игры.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-3-shared refactor/phase-2-css-scripts
mkdir src\core, src\audio, src\input -Force
# создать файлы и перенести код; в index.html: <script type="module" src="/src/main.js">
npm run lint; npm run build; npm run dev
git add .; git commit -m "refactor(phase3): общий слой device/audio/input, Three.js из npm"
```

### Фаза 4. Акт 1: рендер и процедурные текстуры
- **Цель:** вынести генерацию текстур (~170 строк) и настройку renderer/scene/света в `src/render/textures.js` и `src/render/threeScene.js`.
- **Риск:** низкий–средний (общие `TEX`/`MAT`).
- **Проверка:** квартира, город и лес выглядят как раньше.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-4-render refactor/phase-3-shared
mkdir src\render -Force
npm run lint; npm run build; npm run dev
git add .; git commit -m "refactor(phase4): рендер и процедурные текстуры"
```

### Фаза 5. Акт 1: мир (квартира, город, лес) и игрок
- **Цель:** `buildApartment`, `buildCity`, `buildForest`, `createCar`, `createBuilding` → `src/acts/act1/world/*`. Движение и коллизии → `player.js`.
- **Заодно:** объединить мобильную и десктопную версии города через настройки качества из `device.js` (осторожно, это изменение логики; лучше отдельным коммитом).
- **Риск:** средний. `clearWorld`, `colliders`, `interactables` общие.
- **Проверка:** переходы квартира → город → лес, видео за окном после старта, производительность на Android.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-5-act1-world refactor/phase-4-render
mkdir src\acts\act1\world -Force
npm run lint; npm run build; npm run dev
git add .; git commit -m "refactor(phase5): мир и игрок Акта 1"
```

### Фаза 6. Акт 1: сюжет, взаимодействия, катсцены
- **Цель:** `flags`, `STATE`, `switch` в `tryInteractAct1`, субтитры → `src/acts/act1/story/*`. Тексты → `texts.ru.js`. Новости 1 и 2 и печать текста → `src/cutscenes/*`. Все `window.*`-мосты (`onVideoEnd`, `startNews2`, `onNews2Start/End`, `startNewsTyping`) заменяются шиной событий `src/core/eventBus.js`.
- **Риск:** высокий. Здесь больше всего сюжетных условий.
- **Проверка:** полный проход сюжета Акта 1: трещина → кровать → вторая новость → раковина → ТВ → дверь → Гнида → КГБ → трещина → город → лес.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-6-story refactor/phase-5-act1-world
mkdir src\acts\act1\story, src\cutscenes -Force
npm run lint; npm run build; npm run dev
git add .; git commit -m "refactor(phase6): сюжет и катсцены через шину событий"
```

### Фаза 7. Акт 2 (raycaster) и UI
- **Цель:** `startAct2`/`initAct2Game` и всё до блока новостей → `src/acts/act2/*`. HUD, инвентарь, минимапа, меню, кодовая панель → `src/ui/*`. Inline `onclick="pressKey()"` заменяются на `addEventListener`.
- **Риск:** средний. Свой цикл `loop`, связь с мобильным управлением через `act2State`.
- **Проверка:** переход в Акт 2, аномалии, кассеты, код 505, монстр, концовки.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-7-act2-ui refactor/phase-6-story
mkdir src\acts\act2, src\ui -Force
npm run lint; npm run build; npm run dev
git add .; git commit -m "refactor(phase7): Акт 2 и UI"
```

### Фаза 8. Ассеты, чистка, README
- **Цель:** все медиа в `public/assets/{audio,video}`, единые пути (`/assets/...`) вместо `../`. Решить судьбу `news.gif` (не используется) и `view_window.jpg` из `working-v1`. Убрать оставшиеся `window.*` и маркер `v14`. Обновить README под реальную структуру.
- **Риск:** низкий, но легко ошибиться в путях.
- **Проверка:** вкладка Network без 404, `npm run build` + `npm run preview`.
- **PowerShell:**
```powershell
git checkout -b refactor/phase-8-assets refactor/phase-7-act2-ui
mkdir public\assets\audio, public\assets\video -Force
git mv game/rain.mp3 public/assets/audio/
git mv game/instructions.wav public/assets/audio/
git mv news1.mp3 public/assets/audio/
git mv news.mp4 public/assets/video/
git mv wind1.mp4 public/assets/video/
npm run build; npm run preview
git add .; git commit -m "chore(phase8): единая папка ассетов, README"
```

### Фаза 9. Тесты и слияние
- **Цель:** smoke-тесты Playwright на ключевые переходы (старт, видео на окне, обе новости, переход в Акт 2), GitHub Actions на `lint` + `build`.
- **Слияние в `main`** только после ручного прохода всей игры на ПК и Android.
```powershell
npm i -D @playwright/test
npx playwright install chromium
npx playwright test
```

---

## 5. С чего начать
1. Применить **Фазу 0** (патч уже готов) и проверить игру.
2. Решить, нужен ли Vite. Он даёт сборку, npm-версию Three.js и удобный dev-сервер. Альтернатива без сборки: нативные ES-модули через любой статический сервер. Структура папок из раздела 3 подходит для обоих вариантов.
3. Идти по фазам 1 → 9, по одной ветке на фазу.
