# EdgePanel

**Sleek, zero-overhead edge app launcher for iOS 15.0 – 26.x (Rootless).**  
**Лёгкая и быстрая боковая панель быстрого запуска приложений для iOS 15.0 – 26.x (Rootless).**

---

[🇺🇸 English](#-english) • [🇷🇺 Русский](#-русский)

---

## English

### Overview
**EdgePanel** brings the classic touch-screen side launcher experience to modern iOS, reimagined with Apple's native design language, **Liquid Glass** support (iOS 26+), Home Screen icon tinting synchronization (iOS 18+), and a strict **zero-idle overhead** architecture that preserves battery life and RAM.

### Key Features
* **Zero-Idle Overhead & Memory Efficiency:** When closed, only a lightweight flat trigger strip sits at the screen edge without active blur layers or background timers. Blur views, app drawers, and search controllers are allocated strictly on demand and completely unloaded upon dismissal.
* **Native iOS Materials (Blur & Liquid Glass):** Uses continuous-corner `UIBlurEffect` on iOS 15–18 and automatically switches to native runtime `UIGlassEffect` (**Liquid Glass**) on iOS 26+.
* **Home Screen Icon Sync (iOS 18+):** When set to the *System* theme, EdgePanel reads your Home Screen's active icon configuration — automatically mirroring **Tinted**, **Dark**, or **Large Icons** (with hidden labels) directly from SpringBoard.
* **4 Theme Modes:**
  * **System:** Adapts to system appearance while keeping icon styling synced with your Home Screen.
  * **Light / Dark:** Forces a clean light or dark frosted material.
  * **Scheduled:** Switches between light and dark themes based on custom user-defined hours (`HH:mm`), evaluated on-demand with zero background timers.
* **Smart Context Awareness:**
  * Automatically hides during fullscreen landscape games and video players (`AVPlayerViewController`).
  * Smoothly slides back from the screen edge when returning to portrait orientation.
  * Automatically collapses when pulling up the **Home Bar** to exit an app.
* **Built-in App Drawer & Live Search:** Open the full app grid with instant diacritic-insensitive search (`UISearchTextField`), tap to add/remove pinned apps, or long-press to drag and reorder icons.
* **Customizable Trigger Strip:** Adjust height, thickness, and visibility in Settings, or long-press the strip directly on screen to move it to either the left or right edge at any vertical position.
* **21 Native Languages:** Automatic localization (`en`, `ru`, `uk`, `be`, `kk`, `fr`, `de`, `es`, `it`, `pt-BR`, `tr`, `pl`, `zh-Hans`, `zh-Hant`, `ja`, `ko`, `ar`, `he`, `th`, `vi`, `hi`).
* **Built-in Bootloop Guard:** Automatically disables the tweak after 3 consecutive SpringBoard crashes (`ep_off`).

### Gestures & Controls
* **Tap or Swipe Inward** on the edge strip — open the quick-launch panel.
* **Long-Press & Drag** the edge strip — relocate it to the left or right edge and adjust vertical height.
* **Swipe Toward the Edge** or **Tap Outside** — close the panel.
* **Grid Button (`2×2`)** — open the full searchable app drawer.
* **Pencil Button** — enter edit mode to add, remove, or drag-and-drop reorder pinned icons.

### Compatibility & Building
* **Tested On:** iPhone 11 running iOS 18 with Dopamine 3.0
* **Target Range:** iOS 15.0 – 26.x (Rootless jailbreaks: Dopamine, Palera1n)
* **Architectures:** `arm64`, `arm64e`
* **Build System:** [Theos](https://theos.dev) (`THEOS_PACKAGE_SCHEME=rootless make package`)

> **Disclaimer:** The author's only test device is an **iPhone 11 running iOS 18 with Dopamine 3.0**. Full functionality is verified on this setup; compatibility with **iOS 26+**, **iOS 17 or lower**, and other device models is implemented via safe runtime checks, but cannot be guaranteed due to the lack of physical hardware for testing.

---

## Русский

### О проекте
**EdgePanel** — это боковая панель быстрого запуска приложений для iOS 15.0 – 26.x (Rootless), она была задуманна как отдельный компонент для другого проекта из соседнего репозитория, но решил переделовать его под классические выдвижные панели первых сенсорных телефонов на java, по типу телефонов samsung star и была переосмысленная в эстетике Apple с этими вашими жидкими задницами и блюром на каждом шагу. Твик спроектирован с упором на работу на таймингах (событиях, мне просто по кайфу называть тайминг) системы и **нулевую нагрузку на батарею и память в режиме покоя**.

### Основные возможности
* **0% нагрузки в покое и экономия ОЗУ:** пока панель закрыта, у края экрана находится только лёгкий плоский язычок без живого размытия и фоновых таймеров. Стеклянные подложки, сетка всех приложений и поиск создаются строго в момент открытия и полностью выгружаются из памяти при закрытии.
* **Нативные материалы iOS (Blur и Liquid Glass):** на iOS 15–18 используется системное размытие с непрерывным скруглением углов, а на iOS 26+ автоматически подключается нативный эффект **Liquid Glass** (`UIGlassEffect`).
* **Синхронизация с рабочим столом (iOS 18+):** в режиме «Как в системе» твик считывает конфигурацию значков главного экрана и автоматически повторяет **Тонированные цветом**, **Тёмные** или **Крупные иконки** (без текстовых подписей) прямо с рабочего стола iPhone.
* **4 режима оформления:**
  * **Как в системе:** подложка следует за темой системы, а внешний вид и размер значков синхронизируются с рабочим столом.
  * **Светлая / Тёмная:** принудительно фиксирует светлое или тёмное матовое стекло.
  * **По расписанию:** переключает светлую и тёмную тему по заданным пользователем часам (`ЧЧ:ММ`) без использования фоновых таймеров.
* **Умное поведение в системе:**
  * Мгновенно скрывается в горизонтальных играх и полноэкранных видеоплеерах (`AVPlayerViewController`).
  * Плавно выезжает из-за кромки экрана при возврате в портретный режим.
  * Автоматически сворачивается при свайпе вверх за нижнюю полоску (**Home Bar**) для выхода из приложения.
* **Меню «Все приложения» и живой поиск:** быстрый поиск по всем установленным программам (`UISearchTextField`), добавление/удаление значков в одно касание и перетаскивание (Drag & Drop) для смены порядка иконок.
* **Гибкая настройка язычка:** регулировка высоты, толщины и видимости в «Настройках», а также перенос полоски на левый или правый край экрана долгим удержанием.
* **21 язык интерфейса:** автоматический выбор языка по настройкам iPhone (`ru`, `en`, `uk`, `be`, `kk`, `fr`, `de`, `es`, `it`, `pt-BR`, `tr`, `pl`, `zh-Hans`, `zh-Hant`, `ja`, `ko`, `ar`, `he`, `th`, `vi`, `hi`).
* **Защита от бутлупа:** встроенный предохранитель автоматически отключает твик после 3 неудачных запусков SpringBoard (`ep_off`).

### Жесты и управление
* **Короткий тап или свайп от края внутрь** — открыть панель быстрого запуска.
* **Долгое удержание и перетаскивание язычка** — перенести полоску на левый или правый край и выбрать высоту.
* **Свайп обратно к краю** или **тап по экрану** — закрыть панель.
* **Кнопка сетки (`2×2`)** — открыть список всех установленных приложений с поиском.
* **Кнопка карандаша** — режим редактирования (добавление, удаление и сортировка значков).

### Совместимость и сборка
* **Протестировано на:** iPhone 11 с iOS 18 и Dopamine 3.0
* **Целевой диапазон:** iOS 15.0 – 26.x (Rootless: Dopamine, Palera1n)
* **Архитектуры:** `arm64`, `arm64e`
* **Сборка:** [Theos](https://theos.dev) (`THEOS_PACKAGE_SCHEME=rootless make package`)

> **Важное примечание:** из тестовых устройств у автора в наличии есть только **iPhone 11 на iOS 18 с джейлбрейком Dopamine 3.0**. Стабильная работа подтверждена именно на этой конфигурации; поддержка **iOS 26 и выше**, **iOS 17 и ниже**, а также других моделей iPhone заложена через безопасные проверки в рантайме, но **не гарантируется** из-за отсутствия физических устройств для проверки.
