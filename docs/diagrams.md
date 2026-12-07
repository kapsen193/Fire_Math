# UML и DFD диаграммы

## 1. UML-диаграмма структур данных и связей

```mermaid
classDiagram
    class GameScreen {
        <<enumeration>>
        MENU
        SETTINGS
        GAMEPLAY
    }

    class Obstacle {
        +Rectangle rect
        +Color color
        +bool isActive
    }

    class level {
        +Vector2 goblinStartPos
        +vector~int~ activeWallIndices
    }

    class SimulationState {
        +GameScreen currentScreen
        +int currentlevel
        +int score
        +bool isFlying
        +bool goblinAlive
        +bool levelCompleted
        +bool isTyping
        +char formula[256]
        +Vector2 ballPos
        +Vector2 goblinPos
        +LoadLevel(...)
    }

    class mu_Parser {
        +DefineVar(name, ptr)
        +SetExpr(expr)
        +Eval() double
    }

    SimulationState --> GameScreen : текущее состояние
    SimulationState "1" *-- "10" Obstacle : walls[10]
    SimulationState "1" *-- "10" level : stage[10]
    SimulationState --> mu_Parser : расчёт mathY = f(x)
    level ..> Obstacle : включает стены по индексам
```

## 2. DFD диаграмма

```mermaid
flowchart LR
    Player((Игрок)) -->|Формула y = f x, команды| P1[1. Ввод и управление]
    P1 -->|Строка выражения| P2[2. Парсер muParser]
    Levels[(Уровни stage и стены walls)] -->|Позиция цели и активные стены| P3[3. Расчёт движения и коллизий]
    P2 -->|Значение mathY| P3
    P3 -->|Координаты шара, след, очки, статус уровня| P4[4. Рендеринг raylib]
    P4 -->|Графика, текст, траектория| Player
```
