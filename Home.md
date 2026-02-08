🤖 Unitree G1 - Autonomous EV Charging Wiki

Witamy w oficjalnej dokumentacji projektu **AI Robot Lab** poświęconego autonomicznemu podłączaniu ładowarki pojazdów elektrycznych przez humanoidalnego robota Unitree G1 EDU.

## 📚 Struktura dokumentacji
1. **[Sprzęt i bezpieczeństwo] (Hardware)**  
   *Podstawowe protokoły bezpieczeństwa, procedury zatrzymania awaryjnego i specyfikacje sprzętu G1.*
2. **[Konfiguracja oprogramowania](Setup-Guide)**  
   *Instrukcja instalacji ROS 2, Unitree SDK i zależności.*
3. **[Architektura systemu] (Architecture)**  
   *Omówienie modułów percepcji, nawigacji, manipulacji i kontroli misji.*
4. **[Uruchamianie wersji demonstracyjnej] (Running-Demo)**  
   *Jak uruchomić symulację w porównaniu z rzeczywistym działaniem robota.*
5. **[Rozwiązywanie problemów] (Troubleshooting)**  
   *Typowe problemy z połączeniem Unitree, ROS 2 DDS i kalibracją wizji.*

---
### ⚠️ Critical Safety Warning
**Przed uruchomieniem fizycznego robota Unitree G1:**
*   Upewnij się, że pilot **Emergency Stop (E-Stop)** znajduje się w Twojej dłoni i jest sparowany.
*   Nie zbliżaj się do obszaru roboczego robota, gdy węzły (nodes) `manipulation` są aktywne.
*   Przed rozpoczęciem ładowania sprawdź, czy napięcie akumulatora wynosi powyżej 20%.
