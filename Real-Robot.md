Ostrzeżenie: Upewnij się, że wyłącznik awaryjny (E-stop) jest gotowy.

1. Połącz się przez SSH
```bash
    ssh unitree@192.168.123.15
```

2. Uruchom sterowniki sprzętu
```bash
    ros2 launch hardware hardware_interface.launch.py
```

3. Rozpocznij zadanie:

```bash
    ros2 run mission_control start_mission.py
```