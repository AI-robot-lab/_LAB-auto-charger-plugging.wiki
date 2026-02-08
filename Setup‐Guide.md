# Instalacja i konfiguracja środowiska

Ta instrukcja przeprowadzi Cię przez proces przygotowania środowiska deweloperskiego (Workspace).

## Wymagania wstępne
Przed rozpoczęciem upewnij się, że posiadasz:
*   System operacyjny: **Ubuntu 22.04 LTS**
*   Framework: **ROS 2 Humble Hawksbill** (wersja Desktop Full)
*   Biblioteki: **Unitree SDK 2 zainstalowane w systemie**
*   Język: **Python 3.10** lub nowszy

## Instrukcja krok po kroku

### 1. Klonowanie repozytorium
Utwórz katalog roboczy i pobierz kod źródłowy. Zalecamy strukturę katalogów zgodną ze standardem ROS.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/AI-robot-lab/unitree-g1-charging-mission.git
```
