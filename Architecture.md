---

### 4. Architektura systemu (Architecture)
*Tytuł strony: `Architecture`*

```markdown
# Architektura systemu

Projekt wykorzystuje modułową architekturę ROS 2. Komunikacja między modułami odbywa się głównie za pomocą mechanizmu Action Servers, co pozwala na wykonywanie długotrwałych zadań (jak np. "idź do punktu X") z możliwością podglądu postępu i anulowania akcji.

## Przepływ sterowania (Workflow)
Główna logika znajduje się w węźle `mission_manager`. Sekwencja działania wygląda następująco:

1.  `NAV_TO_STATION` - Robot podchodzi do ściany z ładowarką.
2.  `DETECT_HANDLE` - System wizyjny lokalizuje uchwyt.
3.  `MANIPULATE_GRASP` - Ramię chwyta wtyczkę.
4.  `NAV_TO_CAR` - Robot przemieszcza się do pojazdu.
5.  `DETECT_PORT` - Lokalizacja gniazda w samochodzie.
6.  `MANIPULATE_INSERT` - Precyzyjne włożenie wtyczki.

## Opis pakietów (Packages)

### mission_control
*   **Rola:** "Mózg" robota.
*   **Technologia:** Python State Machine.
*   **Działanie:** Wysyła żądania (Action Goals) do niższych warstw i obsługuje sytuacje awaryjne (np. zgubienie celu wizyjnego).

### perception
*   **Rola:** Oczy robota.
*   **Interfejs:** `Detect.action`
*   **Wejście:** Strumień obrazu z kamery RealSense lub wbudowanej kamery Unitree.
*   **Wyjście:** `geometry_msgs/PoseStamped` (pozycja obiektu w przestrzeni 3D).

### navigation
*   **Rola:** Przemieszczanie bazy (nóg).
*   **Interfejs:** `Navigate.action`
*   **Działanie:** Wykorzystuje Unitree SDK do sterowania prędkością (`cmd_vel`) oraz unikania przeszkód na podstawie mapy lub odczytów lokalnych.

### manipulation
*   **Rola:** Sterowanie ramionami i chwytakiem.
*   **Interfejs:** `Manipulate.action`
*   **Logika:** Oblicza kinematykę odwrotną (Inverse Kinematics) dla zadań takich jak `grasp_handle` (chwyć) czy `insert_plug` (włóż).

### charging_interfaces
Pakiet pomocniczy zawierający wyłącznie definicje wiadomości `.action` oraz `.msg`. Wszystkie powyższe pakiety zależą od tego modułu.
---