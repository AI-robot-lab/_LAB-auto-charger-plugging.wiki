# Przewodnik deweloperski

Ten dokument stanowi kompletny zbiór zasad i dobrych praktyk obowiązujących w projekcie Unitree G1 Charging Mission. Celem tych wytycznych jest zapewnienie czytelności kodu, łatwości jego utrzymania oraz bezproblemowej integracji modułów tworzonych przez różne osoby.

## 1. Cykl pracy z systemem kontroli wersji (Git Workflow)

W projekcie stosujemy uproszczony model Git Flow.

### Strategia gałęzi (Branching Strategy)
*   **main:** Gałąź produkcyjna. Kod tutaj musi być zawsze stabilny, przetestowany i gotowy do uruchomienia na robocie. Bezpośrednie wysyłanie zmian (push) do `main` jest zablokowane.
*   **develop:** Gałąź integracyjna (opcjonalna, zależnie od ustaleń zespołu). Tu trafiają funkcje przed finalnym wydaniem.
*   **feature/nazwa-funkcji:** Gałęzie robocze. Tworzone dla każdej nowej funkcjonalności, np. `feature/detect-charging-port`, `feature/improve-walking-gait`.
*   **fix/nazwa-bledu:** Gałęzie naprawcze, np. `fix/lidar-timeout`.

### Konwencja wiadomości (Commit Messages)
Stosujemy standard **Conventional Commits**. Każdy commit powinien zaczynać się od typu zmiany:

*   `feat:` Nowa funkcjonalność (np. `feat: add YOLOv8 node for handle detection`)
*   `fix:` Naprawa błędu (np. `fix: resolve crash when camera disconnects`)
*   `docs:` Zmiany w dokumentacji (np. `docs: update setup guide in README`)
*   `refactor:` Zmiana kodu, która nie wpływa na działanie, ale poprawia jakość (np. `refactor: simplify state machine logic`)
*   `test:` Dodanie lub naprawa testów

### Pull Requests (PR)
1.  Przed utworzeniem PR upewnij się, że Twój kod kompiluje się bez błędów i ostrzeżeń.
2.  Opis PR powinien zawierać sekcję "Testing", wyjaśniającą jak zweryfikować zmiany (np. "Uruchom symulację X i sprawdź logi Y").
3.  Wymagane jest zatwierdzenie (Review) przez co najmniej jednego innego członka zespołu.

## 2. Konfiguracja środowiska IDE

Zalecanym edytorem jest **Visual Studio Code**.

### Rekomendowane rozszerzenia
*   **Python:** (Microsoft) - obsługa lintingu i debugowania.
*   **C/C++:** (Microsoft) - obsługa IntelliSense.
*   **ROS:** (Microsoft) - pozwala na podgląd plików URDF, uruchamianie plików `.launch` z poziomu edytora.
*   **CMake:** (Twxs) - podświetlanie składni plików budowania.

### Konfiguracja VS Code dla ROS 2
Aby VS Code widział pakiety ROS 2 (i nie podkreślał importów na czerwono), uruchom go z terminala, w którym załadowano środowisko:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
code .
```

## 3. Standardy kodu ROS 2 (Best Practices)

### Ogólne zasady
1.  **Logowanie:** Nigdy nie używaj `print()` (Python) ani `std::cout` (C++). Używaj systemowych loggerów ROS 2. Pozwala to na filtrowanie logów i zapisywanie ich do plików, a także dodaje znaczniki czasu.
    *   *Python:* `self.get_logger().info('System initialized')`
    *   *C++:* `RCLCPP_INFO(this->get_logger(), "System initialized");`
2.  **Parametryzacja:** Nie wpisuj wartości liczbowych "na sztywno" (hardcoding). Wszystkie stałe (np. timeouty, progi detekcji, prędkości maksymalne) muszą być parametrami ROS, wczytywanymi z plików `.yaml`.
3.  **Ścieżki:** Nigdy nie używaj bezwzględnych ścieżek do plików (np. `/home/user/ros2_ws/...`). Używaj pakietu `ament_index_python` lub `ros2 packages`, aby dynamicznie znajdować ścieżki.

### Wytyczne dla Pythona
*   Przestrzegaj standardu **PEP 8**.
*   Używaj **Type Hinting** (typowania). To znacznie ułatwia zrozumienie, co funkcja przyjmuje i zwraca.

    ```python
    # Źle
    def move_arm(target):
        ...

    # Dobrze
    from geometry_msgs.msg import PoseStamped
    def move_arm(target: PoseStamped) -> bool:
        ...
    ```
*   Struktura węzła powinna opierać się na klasach dziedziczących po `Node`.

### Wytyczne dla C++
*   Przestrzegaj standardu **Google C++ Style Guide**.
*   Używaj inteligentnych wskaźników (`std::shared_ptr`, `std::unique_ptr`) zamiast surowych wskaźników (`new`/`delete`), aby uniknąć wycieków pamięci.
*   Stosuj kompozycję węzłów w oparciu o `rclcpp::Node`.

## 4. Struktura pakietów i plików

Każdy pakiet w repozytorium powinien zachowywać spójną strukturę:

```text
my_package/
├── config/             # Pliki konfiguracyjne .yaml
├── launch/             # Pliki startowe .launch.py
├── src/                # Kod źródłowy C++
├── my_package/         # Kod źródłowy Python (moduły)
├── include/            # Nagłówki C++ (.hpp)
├── action/             # Definicje akcji (.action)
├── msg/                # Definicje wiadomości (.msg)
├── srv/                # Definicje usług (.srv)
├── test/               # Testy jednostkowe i integracyjne
├── CMakeLists.txt      # Konfiguracja budowania C++
├── package.xml         # Definicja zależności
└── setup.py            # Konfiguracja instalacji Python
```

### Zarządzanie zależnościami (package.xml)
Każda biblioteka, której używasz w kodzie (np. `cv_bridge`, `geometry_msgs`), musi być wymieniona w pliku `package.xml`.

*   `<depend>`: Zależności wspólne dla budowania i uruchamiania.
*   `<exec_depend>`: Zależności potrzebne tylko podczas działania (głównie Python).
*   `<test_depend>`: Biblioteki potrzebne tylko do testów (np. `pytest`, `ament_lint_auto`).

Prawidłowe wypełnienie tego pliku jest kluczowe dla działania narzędzia `rosdep`.

## 5. Tworzenie interfejsów (Messages & Actions)

W projekcie używamy głównie Akcji (Actions) do długotrwałych zadań.

### Definiowanie .action
Pliki `.action` umieszczamy w pakiecie `charging_interfaces`. Składają się z trzech sekcji oddzielonych potrójnymi myślnikami:

```text
# Goal (Cel)
geometry_msgs/Pose target_pose
---
# Result (Wynik końcowy)
bool success
string error_message
---
# Feedback (Informacja zwrotna w trakcie)
float32 distance_remaining
string current_state
```

Pamiętaj: po dodaniu nowej definicji musisz ponownie skompilować pakiet interfejsów (`colcon build --packages-select charging_interfaces`), a następnie wykonać `source install/setup.bash`, aby inne pakiety je "zobaczyły".

## 6. Testowanie i jakość kodu

W robotyce testowanie na sprzęcie jest kosztowne i ryzykowne. Dlatego kładziemy nacisk na testy automatyczne.

### Linting (Automatyczne sprawdzanie stylu)
ROS 2 posiada wbudowane narzędzia do sprawdzania jakości kodu. Uruchamiaj je regularnie:

```bash
# Sprawdzenie stylu kodu w pakiecie
colcon test --packages-select nazwa_pakietu --ctest-args -R copyright
colcon test --packages-select nazwa_pakietu --ctest-args -R flake8
colcon test --packages-select nazwa_pakietu --ctest-args -R cpplint
```

### Testy jednostkowe (Unit Tests)
Pisząc logikę (np. obliczanie kąta podejścia do ładowarki), pisz dla niej testy, które nie wymagają uruchamiania całego ROS-a. Umieszczaj je w folderze `test/`.

### Uruchamianie testów
Aby uruchomić wszystkie testy w projekcie i zobaczyć wyniki:

```bash
colcon test
colcon test-result --verbose
```

## 7. Debugowanie i diagnostyka

### Nagrywanie danych (Rosbag)
Jeśli napotkasz błąd, którego nie możesz odtworzyć, nagraj dane z sensorów i logi, aby przeanalizować je później (lub wysłać innemu deweloperowi).

```bash
# Nagrywanie wszystkich tematów
ros2 bag record -a

# Nagrywanie wybranych tematów (np. kamery i logów)
ros2 bag record /camera/image_raw /rosout
```

### Wizualizacja
*   **Rviz2:** Do podglądu chmury punktów, modelu robota (URDF) i planowanych ścieżek. Zapisuj swoje konfiguracje widoku w katalogu `config/rviz/`, aby inni mogli z nich korzystać.
*   **Rqt:** Uniwersalne narzędzie do rysowania wykresów (`rqt_plot`), podglądu drzewa tematów (`rqt_graph`) i ręcznego wysyłania wiadomości (`rqt_publisher`).