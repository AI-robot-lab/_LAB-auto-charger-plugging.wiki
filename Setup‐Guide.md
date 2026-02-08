# Instalacja i konfiguracja środowiska

Ta instrukcja przeprowadzi Cię przez proces przygotowania środowiska deweloperskiego (`Workspace`).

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

### 2. Instalacja zależności
Użyj narzędzia `rosdep`, aby automatycznie zainstalować brakujące biblioteki systemowe, które są wymagane przez pakiety w repozytorium.

```bash
cd ~/ros2_ws
sudo apt update
rosdep update
rosdep install --from-paths src --ignore-src -y
```

### 3. Budowanie projektu
Skompiluj projekt używając narzędzia `colcon`. Flaga `--symlink-install` jest bardzo przydatna dla studentów, ponieważ pozwala na edycję skryptów w Pythonie bez konieczności ponownej kompilacji po każdej zmianie.

```bash
colcon build --symlink-install
```

### 4. Aktywacja środowiska (`Source`)

Aby terminal "widział" Twoje nowe pakiety, musisz wykonać poniższe polecenie. Należy to robić w każdym nowym oknie terminala (lub dodać do pliku `.bashrc`).

```bash
source install/setup.bash
```
