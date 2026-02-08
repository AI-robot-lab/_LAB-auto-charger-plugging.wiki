**NVIDIA Isaac Sim** to podstawowa, wysokiej jakości aplikacja do symulacji z akceleracją GPU przeznaczona dla robotyki (fizyka, renderowanie), natomiast **Isaac Lab ** to specjalistyczny framework open source oparty na języku Python, zbudowany w oparciu o Isaac Sim, zaprojektowany w celu uproszczenia uczenia się przez wzmocnienie (RL) i planowania ruchu. 

Isaac Sim pełni rolę środowiska wirtualnego świata, a Isaac Lab pełni rolę trenera.

- Isaac Sim (symulator)
Możliwości: fotorealistyczne renderowanie, dokładna fizyka (PhysX), mostki ROS2, symulacja czujników (LiDAR, kamera).
Przebieg pracy: tworzenie scen, importowanie zasobów USD, walidacja sprzętu robota w pętli sprzętowej.

- Isaac Lab (uczeń)
Możliwości: wbudowane środowiska RL, zarządzanie zadaniami, środowiska równoległe do szybkiego szkolenia, obsługa uczenia się przez naśladowanie.
Przebieg pracy: definiowanie zadań szkoleniowych, stosowanie randomizacji dla Sim-to-Real, szkolenie sieci neuronowych. 

Przebieg interakcji
1. Projektowanie w Isaac Sim (konfiguracja sceny/robota).
2. Szkolenie w Isaac Lab (zastosowanie algorytmów RL).
3. Walidacja w Isaac Sim (uruchomienie wnioskowania). 

Uwaga: Isaac Lab nie posiada niezależnego graficznego interfejsu użytkownika; działa w ramach silnika Isaac Sim.

***

![Nvidia_0a](https://github.com/user-attachments/assets/0b567af1-dfdd-4974-8f20-a74756d0174c)

![unnamed(5)](https://github.com/user-attachments/assets/debe936f-279c-4a77-b4ff-dc47c5f890ee)

![unnamed(6)](https://github.com/user-attachments/assets/c25b14c8-cfb6-4237-8087-fcb4bbb78e62)

[Ożywianie_wirtualnych_robotów.mp3](https://github.com/user-attachments/files/25161846/Ozywianie_wirtualnych_robotow.mp3)

[Robotics_Simulation_Deep_Dive.pdf](https://github.com/user-attachments/files/25161850/Robotics_Simulation_Deep_Dive.pdf)

