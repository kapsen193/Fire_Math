# Архитектура проекта Fire Math

## Общее описание
**Fire Math** — десктопная 2D-игра на C++ с использованием графической библиотеки `raylib` (v6.2) и математического парсера `muParser`. Приложение работает в рамках главного игрового цикла (`while (!WindowShouldClose())`) и разделено на четыре логических блока:

1. **Управление экранами (`GameScreen`)** — перечисление состояний (`MENU`, `SETTINGS`, `GAMEPLAY`), определяющее активный экран и обработку кликов мыши и нажатий клавиш.
2. **Уровни и препятствия (`Obstacle`, `level`, `LoadLevel`)** — массив `walls[10]` описывает прямоугольные стены (координаты, размер, цвет и флаг активности `isActive`), а массив `stage[10]` задаёт стартовую позицию гоблина и индексы активных стен для каждого уровня. Функция `LoadLevel()` сбрасывает состояние раунда и включает стены текущего уровня.
3. **Математический движок (`mu::Parser`)** — при нажатии `Enter` передаёт строку `formula` в парсер (`SetExpr`), связывает переменную `x` и на каждом шаге полёта вычисляет `mathY = f(x)` (`Eval()`). Координаты снаряда переводятся из математических в экранные:
   - `ballPos.x = startPos.x + currentX`
   - `ballPos.y = startPos.y - mathY`
4. **Физика, коллизии и рендеринг** — проверяет столкновение круга снаряда с целью (`CheckCollisionCircles`), активными стенами (`CheckCollisionCircleRec`) и границами экрана, обновляет кадры анимации огненного шара и след траектории, после чего отрисовывает кадр.

## Диаграмма архитектуры

```mermaid
flowchart TD
    Input[Ввод пользователя: мышь и клавиатура] --> Screen{Состояние GameScreen}
    Screen -->|MENU| MenuView[Главное меню]
    Screen -->|SETTINGS| SettingsView[Настройки: книга]
    Screen -->|GAMEPLAY| FormulaBuf[Буфер формулы formula]

    FormulaBuf -->|Enter| Parser[mu::Parser: SetExpr]
    Parser --> GameLoop[Игровой цикл raylib]

    GameLoop -->|isFlying == true| StepX[currentX += 5.0f; x_val = currentX]
    StepX --> EvalY[parser.Eval -> mathY]
    EvalY --> CalcPos[ballPos.x = startX + x; ballPos.y = startY - mathY]
    CalcPos --> Trail[Запись точки в trail]
    Trail --> Collide{Проверка коллизий}

    Collide -->|Попадание в гоблина| Win[goblinAlive = false; score += 100; levelCompleted = true]
    Collide -->|Удар о стену или край| StopFly[isFlying = false]
    Collide -->|Свободный полёт| Anim[Анимация кадра огненного шара]

    Win -->|Клавиша F| NextLvl[LoadLevel: следующий уровень]
    NextLvl --> GameLoop

    MenuView --> Render[Отрисовка кадра: BeginDrawing / EndDrawing]
    SettingsView --> Render
    Anim --> Render
    StopFly --> Render
    Win --> Render
