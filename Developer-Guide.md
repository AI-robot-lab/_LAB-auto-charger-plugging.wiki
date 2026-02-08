# Przewodnik deweloperski

Poniżej znajdują się zasady współpracy i rozwoju kodu, które obowiązują w tym projekcie. Pomogą one utrzymać porządek w repozytorium.

## Praca z systemem Git (Git Workflow)
1.  **Main Branch:** Gałąź główna zawiera tylko stabilny i przetestowany kod. Nie pracujemy bezpośrednio na tej gałęzi.
2.  **Feature Branches:** Dla każdego nowego zadania twórz nową gałąź:
    ```bash
    git checkout -b feature/improved-grasping
    ```
3.  **Pull Requests:** Każda zmiana musi zostać zgłoszona jako Pull Request i sprawdzona przez inną osobę (Code Review).

## Standardy kodowania
*   Zachowaj nazewnictwo w języku angielskim dla zmiennych, funkcji, klas i komentarzy w kodzie. Jest to standard branżowy.
*   **Python:** Kod musi być zgodny ze standardem PEP8.
*   **C++:** Kod musi być zgodny z Google C++ Style Guide.
*   **Nodes:** Nie wpisuj wartości liczbowych "na sztywno" w kodzie (hardcoding). Każdy węzeł ROS 2 musi pobierać parametry z plików konfiguracyjnych `.yaml`.

## Narzędzia do debugowania
Podczas pracy korzystaj z narzędzi diagnostycznych ROS 2:

*   **RVIZ2:** Do wizualizacji tego, co "widzi" robot:
    ```bash
    ros2 run rviz2 rviz2 -d config/g1_view.rviz
    ```
*   **Rqt Graph:** Do analizy połączeń między węzłami:
    ```bash
    rqt_graph
    ```