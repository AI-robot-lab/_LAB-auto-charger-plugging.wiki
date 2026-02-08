# Unitree G1 - Charging Mission Wiki
---
Witamy w dokumentacji projektu autonomicznego ładowania pojazdów elektrycznych. Projekt ten ma na celu opracowanie oprogramowania dla robota humanoidalnego Unitree G1 EDU, które pozwoli mu samodzielnie odnaleźć stację ładowania, pobrać wtyczkę i podłączyć ją do portu w pojeździe/krześle.

## Zakres projektu
Projekt integruje cztery kluczowe dziedziny robotyki:

1.  **Perception (Percepcja):** Wykrywanie uchwytu ładowarki oraz portu w samochodzie przy użyciu kamer i algorytmów wizyjnych.
2.  **Mission Control (Kognicja):** Zarządzanie logiką całej operacji i koordynacja pozostałych modułów.
3.  **Navigation (Nawigacja):** Autonomiczne przemieszczanie się robota od stacji dokującej do pojazdu z omijaniem przeszkód.
4.  **Manipulation (Manipulacja):** Planowanie ruchu ramion i sterowanie chwytakiem w celu precyzyjnego wykonania zadania.


<img width="600" height="250" alt="image6" src="https://github.com/user-attachments/assets/f6b7f7f9-fb0d-4836-886f-b4ae6abcc56e" />


***

## Szybki start
*   Jeśli dopiero zaczynasz pracę: przejdź do sekcji **[Instalacja i konfiguracja](Setup‐Guide)**.
*   Jeśli chcesz zrozumieć, jak działa kod: zobacz **[Architektura systemu](Architecture)**.
*   Jeśli pracujesz z fizycznym robotem: koniecznie przeczytaj **[Bezpieczeństwo i kalibracja](Hardware-Safety)**.

## Wymagania systemowe
Ten projekt jest budowany w oparciu o framework **ROS 2 Humble** lub **Jazzy**. Upewnij się, że Twój system operacyjny (Ubuntu) jest kompatybilny z tymi wersjami.