# EdgePanel

**Sleek, zero-overhead edge app launcher for iOS 15.0 – 26.x (Rootless). (Guaranteed to work on iOS 18... probably)**  
**Лёгкая и быстрая боковая панель быстрого запуска приложений для iOS 15.0 – 26.x (Rootless). (гарантированная работа на ios-18 и то не точно)**

---

[🇺🇸 English](#english) • [🇷🇺 Русский](#русский)

---

## English

### About the Project
**EdgePanel** is a side quick-launch app panel for iOS 15.0 – 26.x (Rootless). It was originally conceived as a standalone component for another project in a neighboring repository, but I decided to rework it into the classic pull-out panels from early Java touchscreen phones—like the Samsung Star—and reimagined it in Apple's aesthetic with all that "liquid glass" (liquid ass, as we joke) and blur at every step. The tweak is designed around running on system timings (events)—I just enjoy calling it that))—with zero battery and memory overhead while idle (though no promises).

Forgot to mention: the project itself was built on pure enthusiasm, a Vkusno — i tochka sock sandwich (late 2026 edition), and free Claude Sonnet limits. And yeah, the author is no saint to lie to users claiming the tweak was handwritten from scratch.

### Key Features
* **0% Idle Load & RAM Savings:** While the panel is closed, only a lightweight flat trigger tab sits at the edge of the screen with no live blur or background timers. Glass backdrops, the all-apps grid, and search are created on the fly when opened and completely unloaded from memory upon closing.
* **Native iOS Materials (Blur & Liquid Glass):** Uses system blur with continuous corner curves on iOS 15–18, and automatically enables the native **Liquid Glass** effect (`UIGlassEffect`) on iOS 26+ (untested due to not having another iPhone 11 running iOS 26).
* **Home Screen Sync (iOS 18+):** In "System" mode, the tweak reads your Home Screen's icon configuration and automatically mirrors **Tinted**, **Dark**, or **Large Icons** (without text labels) straight from your iPhone's Home Screen.
* **4 Theme Modes:**
  * **System:** The backdrop follows the system theme, while icon appearance and size stay synced with the Home Screen.
  * **Light / Dark:** Forces a light or dark frosted glass look.
  * **Scheduled:** Switches between light and dark themes at user-defined hours (`HH:MM`) without using background timers.
* **Smart System Behavior:**
  * Instantly hides during landscape games and fullscreen video players (`AVPlayerViewController`).
  * Smoothly slides out from the screen edge when returning to portrait mode.
  * Automatically collapses when swiping up on the **Home Bar** to exit an app.
* **All Apps Menu & Live Search:** Fast search across all installed apps (`UISearchTextField`), one-tap adding/removing of icons, and drag-and-drop reordering.
* **Flexible Tab Customization:** Adjust height, thickness, and visibility in Settings, or long-press and drag the strip to move it to the left or right edge of the screen.
* **21 Interface Languages:** Automatically selects the language based on your iPhone settings (`ru`, `en`, `uk`, `be`, `kk`, `fr`, `de`, `es`, `it`, `pt-BR`, `tr`, `pl`, `zh-Hans`, `zh-Hant`, `ja`, `ko`, `ar`, `he`, `th`, `vi`, `hi`).
* **Bootloop Protection:** Built-in safeguard automatically disables the tweak after 3 failed SpringBoard launches (`ep_off`).

### Gestures & Controls
* **Short tap or inward swipe from the edge** — open the quick-launch panel.
* **Long-press and drag the tab** — move the strip to the left or right edge and set its vertical position.
* **Swipe back toward the edge** or **tap the screen** — close the panel.
* **Grid button (`2×2`)** — open the full searchable list of installed apps.
* **Pencil button** — enter edit mode (add, remove, and reorder icons).

### Compatibility & Building
* **Tested on:** iPhone 11 running iOS 18 with Dopamine 3.0
* **Target range:** iOS 15.0 – 26.x (Rootless: Dopamine, Palera1n)
* **Architecture:** `arm64`, `arm64e`
* **Build system:** [Theos](https://theos.dev) (`THEOS_PACKAGE_SCHEME=rootless make package`)

> **Important Note:** The only test device the author owns is an **iPhone 11 on iOS 18 with the Dopamine 3.0 jailbreak**. Stable operation is confirmed on this specific setup; support for **iOS 26 and above**, **iOS 17 and below**, as well as other iPhone models is implemented via safe runtime checks, but **is not guaranteed** due to the lack of physical devices for testing.

---

## Русский

### О проекте
**EdgePanel** — это боковая панель быстрого запуска приложений для iOS 15.0 – 26.x (Rootless), она была задуманна как отдельный компонент для другого проекта из соседнего репозитория, но решил переделовать его под классические выдвижные панели первых сенсорных телефонов на java, по типу телефонов samsung star и была переосмысленная в эстетике Apple с этими вашими жидкими задницами и блюром на каждом шагу. Твик спроектирован с упором на работу на таймингах (событиях) мне просто по кайфу так называть)) системы и нулевой нагрузки на батарею и память в режиме покоя(но это не точно).

Забыл написать, сам проект был сделан на энтузиазме (из-за поста daniel myslivets про переделку explorer'a от windows 95) за бутерброда из носка вкусно и точка (конца 2026 года) и лимитов бесплатного claude sonnet 5.5. и да автор не святоша чтобы врать пользователю, что твик был написан его руками.

### Основные возможности
* **0% нагрузки в покое и экономия ОЗУ:** пока панель закрыта, у края экрана находится только лёгкий плоский язычок без живого размытия и фоновых таймеров. Стеклянные подложки, сетка всех приложений и поиск создаются в момент открытия и полностью выгружаются из памяти при закрытии.
* **Нативные материалы iOS (Blur и Liquid Glass):** на iOS 15–18 используется системное размытие с непрерывным скруглением углов, а на iOS 26+ (не проверенно из-за отсутствии ещё одного iphone 11 с ios 26) автоматически подключается нативный эффект **Liquid Glass** (`UIGlassEffect`).
* **Синхронизация с рабочим столом (iOS 18+):** в режиме «Как в системе» твик считывает конфигурацию значков главного экрана и автоматически повторяет **Тонированные цветом**, **Тёмные** или **Крупные иконки** (без текстовых подписей) прямо с рабочего стола iPhone.
* **4 режима оформления:**
  * **Как в системе:** подложка следует за темой системы, а внешний вид и размер значков синхронизируются с рабочим столом.
  * **Светлая / Тёмная:** принудительно фиксирует светлое или тёмное матовое стекло.
  * **По расписанию:** переключает светлую и тёмную тему по заданным пользователем часам (`ЧЧ:ММ`) без использования фоновых таймеров.
* **Умное поведение в системе:**
  * Мгновенно скрывается в горизонтальных играх и полноэкранных видеоплеерах (`AVPlayerViewController`).
  * Плавно выезжает из-за кромки экрана при возврате в портретный режим.
  * Автоматически сворачивается при свайпе вверх за нижнюю полоску (**Home Bar**) для выхода из приложения.
* **Меню «Все приложения» и живой поиск:** быстрый поиск по всем установленным программам (`UISearchTextField`), добавление/удаление значков в одно касание и перетаскивание для смены порядка иконок.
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
* **Архитектура:** `arm64`, `arm64e`
* **Сборка:** [Theos](https://theos.dev) (`THEOS_PACKAGE_SCHEME=rootless make package`)

> **Важное примечание:** из тестовых устройств у автора в наличии есть только **iPhone 11 на iOS 18 с джейлбрейком Dopamine 3.0**. Стабильная работа подтверждена именно на этой конфигурации; поддержка **iOS 26 и выше**, **iOS 17 и ниже**, а также других моделей iPhone заложена через безопасные проверки в рантайме, но **не гарантируется** из-за отсутствия физических устройств для проверки.
