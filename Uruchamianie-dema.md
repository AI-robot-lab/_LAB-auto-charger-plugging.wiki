# Jak uruchomić

## Symulacja (Gazebo)
Bezpieczne środowisko do testowania logiki i potoków wizyjnych.

```bash
# 1. Uruchom środowisko symulacyjne
ros2 launch g1_gazebo lab_world.launch.py

# 2. Uruchom stos oprogramowania (software stack)
ros2 launch g1_bringup bringup_sim.launch.py