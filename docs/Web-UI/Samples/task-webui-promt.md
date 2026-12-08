# PureFlow — ТЗ: контроллер фильтров очистителя воды на обратном осмосе на базе esp32-wroom-32D

Напиши промт для создания макета web-ui. На нем должен быть схематически нарисован очиститель воды с обратным осмосом
- 5 ступеней, картриджи как на картинке docs\Web-UI\Samples\Типы картриджей для 5-ступенчатого осмоса.png
- хочется видеть прозрачные контейнеры для фильтров, внутри текущий ресурс (сколько воды прошло через фильтр после замены, процент заполнения = 100% ресурс исчерпан, нужна замена) примерно как на картинке docs\Web-UI\Samples\Примерное расположение картриджей на экране web-ui.png, но порядок картриджей другой, как на картинке docs\Web-UI\Samples\Правильный порядок картриджей - первый с правой стороны.png, первый должен начинаться с правой стороны.
- общий стиль - минимализм, в светлой теме в стиле дизайна Apple, будет использоваться как Web-UI
- дополнительно вариант, адаптированный под экран телефона и для устройства в умном доме с Алисой
- еще вариант для GUI на экране размером 320x240, адаптированный для esp32 с использованием библиотеки LVGL 

## Для создания качественного макета (mockup) лучше всего использовать нейросети, генерирующие изображения (Midjourney, DALL-E 3) или специализированные AI-инструменты для UI (v0.dev, Galileo AI). 

Поскольку большинство продвинутых нейросетей лучше понимают английский язык, я составил промты на английском, но с подробным русским описанием и структурой. 

Вот три промта для разных задач, основанные на ваших требованиях.

---
Вы хотите, чтобы UI **физически повторял компоновку** установки (как на 3-й картинке): нижний ряд из трех вертикальных колб (слева направо 3, 2, 1), над ними горизонтальная колба 4 (мембрана), и сверху — более короткая горизонтальная колба 5 (постфильтр).

Такой макет отлично ляжет на **Grid (сетку)** или **Flexbox** в LVGL и в Web-UI.

---

### Вариант 1: Web-UI (Десктоп) в стиле Apple
Этот промт задаст нейросети точную геометрию: 3 вертикальных цилиндра снизу, 1 длинный горизонтальный посередине и 1 короткий сверху.

**Промт (для Midjourney / DALL-E 3):**
> UI/UX design, desktop web dashboard for a smart reverse osmosis water filter. Apple design style, minimalist, light mode, clean white background, rounded corners, soft shadows. Central schematic visualization of a 5-stage filtration system matching physical layout:
> **Bottom row:** Three vertical transparent cylindrical cartridges, ordered from left to right as Stage 3, Stage 2, Stage 1. Water flows right-to-left.
> **Middle row:** One long horizontal transparent cartridge (Stage 4) positioned above the bottom row.
> **Top row:** One shorter horizontal transparent cartridge (Stage 5) positioned above Stage 4.
> Inside each transparent cartridge, a fluid-level or minimalist progress bar indicating filter life (100% = empty/needs replacement). Clean labels: 1, 2, 3, 4, 5. Premium, Dribbble style, high resolution. --ar 16:9

---

### Вариант 2: Мобильный виджет / Умный дом (Алиса)
Для мобильного экрана эта вертикальная стопка из трех уровней будет выглядеть очень гармонично (сверху 5, ниже 4, в самом низу 3-2-1).

**Промт:**
> Mobile web UI design for a smart water purifier, Apple iOS style, light theme. Vertical layout for smartphone or smart home widget. Top status header with a water drop icon.
> Central graphic: A schematic of a 5-stage reverse osmosis filter matching physical layout. **Bottom:** Three vertical transparent cartridges (left to right: 3, 2, 1). **Middle:** One horizontal cartridge (4) above them. **Top:** One shorter horizontal cartridge (5).
> Each cartridge is a transparent glass-like container with a circular or vertical progress indicator inside showing filter resource. Minimalist, soft blue accents, highly intuitive.

---

### Вариант 3: GUI для ESP32 (Экран 320x240, LVGL + LCD Wizard)
Для LCD Wizard нам нужен максимально плоский (Flat) дизайн без 3D-эффектов стекла, чтобы не перегружать ESP32. Вместо прозрачности используем светлую заливку и рамки.

**Промт:**
> Embedded GUI design reference for LVGL library, 320x240 pixels resolution. Light theme, flat minimalist design. Schematic 2D layout of a 5-stage reverse osmosis filter.
> **Layout structure:** Bottom row contains three vertical rounded rectangles (left to right: Stage 3, Stage 2, Stage 1). Middle row contains one wide horizontal rounded rectangle (Stage 4) spanning the width. Top row contains one shorter horizontal rounded rectangle (Stage 5).
> Inside each rectangle: a simple vertical or horizontal solid progress bar indicating filter life. Labels: 1, 2, 3, 4, 5. Top status bar with water quality text and Wi-Fi icon. High contrast, pixel-perfect, clean lines, limited color palette (white, light gray, blue). Optimized for small TFT screens.

---

### 💡 Как собрать этот макет в LCD Wizard (LVGL)

Так как в LCD Wizard нет готового виджета «труба», мы собираем его из базовых прямоугольников (`lv_obj`).

1. **Сетка (Grid Layout):**
   Разделите экран 320x240 на 3 горизонтальные зоны:
   * Верхняя зона (Высота ~40px): Статус-бар (иконка Wi-Fi, качество воды, температура).
   * Центральная зона (Высота ~160px): Сама схема фильтров.
   * Нижняя зона (Высота ~40px): Кнопки управления или общий объем прошедшей воды.

2. **Реализация схемы (Центральная зона):**
   * **Ряд 3 (Верхний):** Создайте `lv_obj` (Горизонтальный фильтр 5). Сделайте его короче (например, ширина 120px), разместите по центру. Внутри — `lv_bar` (горизонтальный).
   * **Ряд 2 (Средний):** Создайте `lv_obj` (Горизонтальный фильтр 4 — мембрана). Сделайте его на всю ширину (например, 260px). Внутри — `lv_bar`.
   * **Ряд 1 (Нижний):** 
     * Создайте контейнер, включите для него Flexbox (Row). 
     * Добавьте 3 объекта `lv_obj` (вертикальные фильтры). 
     * **Важно для порядка:** Первый добавленный объект встанет слева. Значит, добавляем: сначала Фильтр 3 (слева), затем Фильтр 2 (по центру), затем Фильтр 1 (справа). 
     * В каждом из них разместите вертикальный `lv_bar` (снизу вверх), который будет показывать остаток ресурса.

3. **Стилизация (Apple Style):**
   * Задайте всем внешним контейнерам фильтров `Radius = 10` (скругленные углы) и `Border Width = 1`, цвет рамки — светло-серый.
   * Цвет индикатора (`Indicator`) внутри `lv_bar` сделайте градиентным или просто ярко-синим. Если ресурс < 10%, скрипт на C (в ESP-IDF) должен менять цвет индикатора на красный.
   * Для «прозрачности» в LVGL можно задать `Opacity = 200` для фона колбы, но на TFT-экранах ESP32 это может выглядеть грязно. Лучше использовать просто очень светлый серо-голубой цвет заливки (`#F0F4F8`).

4. **Оптимизация под ESP32-WROOM-32D:**
   * В LCD Wizard используйте **только шрифты**, встроенные в LVGL (Montserrat 12, 14, 16). Кастомные шрифты съедят флеш-память.
   * Не используйте картинки для иконок капли или Wi-Fi. Используйте символы из встроенных шрифтов (например, FontAwesome, если подключите) или просто текстовые метки.

Сгенерируйте картинку по 3-му промту, и вы получите идеальный референс, с которого сможете 1-в-1 перенести координаты (X, Y) и размеры (Width, Height) в интерфейс LCD Wizard!