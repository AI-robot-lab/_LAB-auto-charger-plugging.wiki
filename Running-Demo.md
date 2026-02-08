# Uruchamianie projektu

Poniżej znajdziesz instrukcję uruchamiania systemu w dwóch trybach: symulacji (`Mock`) oraz na rzeczywistym robocie.

## A. Tryb Symulacji (`Mock Mode`)
Jest to bezpieczny tryb do testowania logiki Maszyny Stanów bez ryzyka uszkodzenia sprzętu. Węzły sprzętowe są tu zastąpione przez "atrapy" (`Mock Nodes`), które symulują poprawne wykonanie zadania po upływie kilku sekund.

1. Otwórz terminal i uruchom główny plik startowy z parametrem czasu symulacji:
   
```bash
   ros2 launch mission_control system_bringup.launch.py use_sim_time:=true
```

2. Obserwuj logi w terminalu. Powinieneś widzieć poprawne przejścia między stanami, np.:
   ```text
   [INFO] State: NAV_TO_STATION -> Success
   [INFO] State: DETECT_HANDLE -> Object found at [x: 1.2, y: 0.5]
   ```

## B. Tryb Rzeczywisty (Real Robot)
Wymaga fizycznego dostępu do robota Unitree G1. Zachowaj szczególną ostrożność.

1. Upewnij się, że jesteś podłączony do tej samej sieci co robot (sprawdź poleceniem `ping 192.168.123.xx`). #sprawdzić jakie było IP

2. Uruchom sterowniki niskopoziomowe (hardware interface):
   ```bash
   ros2 launch g1_hardware hardware_interface.launch.py
   ```
3. W osobny oknie uruchom logikę misji:
   ```bash
   ros2 launch mission_control system_bringup.launch.py use_sim_time:=false
   ```
