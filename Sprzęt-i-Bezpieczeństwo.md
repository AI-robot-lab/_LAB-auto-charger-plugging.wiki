# Hardware & Safety Protocols
Kluczowa strona dla każdego, kto dotyka fizycznego robota.

## Procedury awaryjne
W przypadku nieprawidłowego działania lub utraty kontroli:
1. **NATYCHMIAST naciśnij przycisk E-Stop** na pilocie zdalnego sterowania.
2. Wyłącz zasilanie baterii za pomocą głównego przełącznika z tyłu.

## Specyfikacja Unitree G1 EDU
*   **Sieć:**
    *   Adres IP robota: `192.168.123.XX` (domyślny) # sprawdzić, jaki to był
    *   Adres IP komputera deweloperskiego: musi znajdować się w podsieci `192.168.123.XX`.
    *   Połączenie: Ethernet (preferowane ze względu na niskie opóźnienia) lub WiFi 5 GHz.
*   **Czujniki:**
    *   Kamera głowowa: RealSense D435i / zintegrowana kamera Unitree.
    *   Lidar: Lidar 3D (zamontowany na klatce piersiowej).
    *   Przeguby: 23+ aktywnych przegubów o swobodzie ruchu.

## Kalibracja
Przed przystąpieniem do zadania „Plug-in" task”:
1. **Zero Calibration:** Uruchom skrypt `calibrate_zero`, gdy robot znajduje się w pozycji wiszącej.
2. **Hand-Eye Calibration:** Użyj pliku `calibration/hand_eye_solver.py` z płytką ChArUco, aby wyrównać kamerę nadgarstkową z chwytakiem.
