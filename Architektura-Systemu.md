# Architektura systemu

Projekt opiera się na modułowej architekturze ROS 2 sterowanej przez centralną maszynę stanów.

## 1. Kontrola misji (`mission_control`)
*   **Typ:** maszyna stanów w języku Python (SMACH / drzewo zachowań).
*   **Rola:** Koordynuje logikę wysokiego poziomu.
*   **Stany:** `IDLE` -> `NAV_TO_STATION` -> `DETECT_HANDLE` -> `GRASP` -> `NAV_TO_CAR` -> `ALIGN` -> `INSERT` -> `RELEASE`.

## 2. Percepcja (`perception`)
*   **Dane wejściowe:** strumienie RGB-D z kamer umieszczonych na głowie i nadgarstku.
*   **Dane wyjściowe:**
*   `/perception/charger_handle_pose` (PoseStamped)
*   `/perception/car_port_pose` (PoseStamped)
*   **Technologia:** YOLOv8 do wykrywania obiektów + PnP do szacowania pozycji.

## 3. Nawigacja (`navigation`)
*   **Stos:** Nav2 (Navigation 2) lub Unitree Walking SDK.
*   **Rola:** Przenosi podstawę robota ze stacji do samochodu. Obsługuje omijanie przeszkód.

## 4. Manipulacja (`manipulation`)
*   **Planowanie:** MoveIt 2 / niestandardowy solwer IK.
*   **Czynności:**
*   `Reach`: Przesuń TCP do pozycji przed chwytem.
*   `CompliantInsert`: Przesuń do przodu z kontrolą impedancji, aby obsłużyć kontakt z gniazdem.