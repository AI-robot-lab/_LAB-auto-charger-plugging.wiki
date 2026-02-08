---

# Rozwiązywanie problemów (Troubleshooting)

Ta strona zawiera listę najczęściej spotykanych problemów podczas pracy z projektem oraz sposoby ich rozwiązania. Zanim zgłosisz błąd (Issue) lub zapytasz na kanale dyskusyjnym, sprawdź, czy Twojego problemu nie ma na poniższej liście.

---
## 1. Problemy ogólne z ROS 2

### Błąd: "Package 'mission_control' not found" lub "Command not found"
**Objawy:** Po wpisaniu polecenia `ros2 run` lub `ros2 launch`, terminal zwraca błąd o braku pakietu.
**Przyczyna:** Terminal nie "wie", gdzie znajdują się Twoje skompilowane pakiety.
**Rozwiązanie:**
W każdym nowym oknie terminala musisz załadować środowisko. Wykonaj:
```bash
source install/setup.bash
```
Aby nie robić tego ręcznie za każdym razem, dodaj tę linię na końcu pliku `~/.bashrc`.

### Błąd: "No executable found"
**Objawy:** ROS 2 widzi pakiet, ale nie widzi konkretnego węzła (pliku wykonywalnego).
**Przyczyna:**
1.  Plik Python nie ma nadanych uprawnień do wykonywania.
2.  Brak wpisu w pliku `setup.py` (sekcja `entry_points`).
**Rozwiązanie:**
Dla plików Python upewnij się, że są wykonywalne:
```bash
chmod +x src/mission_control/mission_control/mission_node.py
```
Następnie przebuduj projekt (`colcon build`) i załaduj środowisko (`source`).

### Błąd: Mieszanie dystrybucji ROS (Humble vs Jazzy)
**Objawy:** Dziwne błędy kompilacji lub brakujące biblioteki.
**Rozwiązanie:**
Upewnij się, że nie masz w systemie zainstalowanych dwóch wersji ROS-a jednocześnie w `.bashrc`. Sprawdź zmienną środowiskową:
```bash
echo $ROS_DISTRO
```
Powinna zwrócić `humble` lub `jazzy`.

---
## 2. Problemy z siecią i połączeniem z robotem

### Robot nie odpowiada na ping
**Objawy:** Komenda `ping 192.168.123.xx` zwraca "Destination Host Unreachable".
**Przyczyna:** Twój komputer nie jest w tej samej podsieci co robot lub kabel Ethernet jest odłączony.
**Rozwiązanie:**
1.  Sprawdź fizyczne połączenie kabla Ethernet.
2.  Ustaw statyczny adres IP na swoim interfejsie sieciowym (Wired Settings):
    *   IPv4 Method: Manual
    *   Address: `192.168.123.55` (lub inny wolny z końcówką inną niż robot)
    *   Netmask: `255.255.255.0`
    *   Gateway: (zostaw puste lub `192.168.123.1`)

### Węzły na PC nie widzą węzłów na robocie
**Objawy:** `ros2 topic list` na PC pokazuje tylko lokalne tematy, mimo że robot jest włączony.
**Przyczyna:** Różne ustawienia `ROS_DOMAIN_ID` lub firewall blokujący ruch UDP (DDS).
**Rozwiązanie:**
1.  Sprawdź ID domeny na obu urządzeniach:
    ```bash
    echo $ROS_DOMAIN_ID
    ```
    Muszą być identyczne (domyślnie 0, w laboratorium często używamy innego numeru, np. 42, aby nie zakłócać pracy innych grup).
2.  Tymczasowo wyłącz firewall na PC, aby sprawdzić, czy to on jest przyczyną:
    ```bash
    sudo ufw disable
    ```

---
## 3. Problemy ze sprzętem Unitree G1

### Błąd: "SDK Init Failed" lub brak reakcji na sterowanie
**Objawy:** Węzeł `hardware_interface` wyrzuca błąd inicjalizacji.
**Przyczyna:** Robot może być w trybie, który blokuje zewnętrzne API (np. tryb "Sport" zablokowany pilotem) lub inna instancja SDK już działa.
**Rozwiązanie:**
1.  Upewnij się, że nikt inny nie jest połączony z robotem.
2.  Zrestartuj usługi na robocie (jeśli masz dostęp SSH) lub zrestartuj całego robota fizycznym przyciskiem.
3.  Sprawdź poziom naładowania baterii. Poniżej pewnego poziomu robot odcina zasilanie silników.

### Przegrzewanie się stawów (Overheating)
**Objawy:** Robot wyłącza się samoczynnie lub w logach pojawia się "Motor overheat protection".
**Przyczyna:** Długotrwałe trzymanie ciężkich przedmiotów na wyciągniętych rękach (statyczne obciążenie).
**Rozwiązanie:**
1.  Zmień pozycję na "Home" (ręce blisko tułowia).
2.  Wyłącz zasilanie silników i odczekaj 10-15 minut.

---
## 4. Problemy z wizją (perception)

### Kamery RealSense nie publikują obrazu
**Objawy:** `ros2 topic hz /camera/color/image_raw` nie zwraca żadnych danych.
**Przyczyna:** Problem z przepustowością USB/Ethernet lub zawieszony sterownik.
**Rozwiązanie:**
1.  Odłącz i podłącz ponownie kamerę USB (jeśli używasz zewnętrznej).
2.  Zrestartuj węzeł kamery:
    ```bash
    ros2 lifecycle set /camera_node shutdown
    ros2 lifecycle set /camera_node activate
    ```

### Detekcja "skacze" lub gubi obiekt
**Objawy:** Pozycja wtyczki (bounding box) jest niestabilna.
**Przyczyna:** Złe oświetlenie lub refleksy na błyszczących powierzchniach samochodu.
**Rozwiązanie:**
1.  Zadbaj o równomierne oświetlenie stacji ładowania (unikaj ostrych cieni).
2.  Skalibruj parametry ekspozycji kamery w pliku `config/camera_params.yaml` (zmniejsz exposure, jeśli obraz jest prześwietlony).

---
## 5. Problemy z manipulacją (MoveIt)

### Błąd: "No motion plan found"
**Objawy:** Robot nie wykonuje ruchu, a w logach pojawia się informacja o niemożności znalezienia ścieżki.
**Przyczyna:**
1.  Cel (Goal Pose) znajduje się poza zasięgiem robota.
2.  Występuje kolizja z samym sobą (Self-Collision) w pozycji startowej lub końcowej.
**Rozwiązanie:**
1.  Sprawdź w Rviz, czy cel jest w zasięgu ramienia.
2.  Spróbuj przesunąć robota bliżej stacji/samochodu/krzesła (użyj nawigacji, aby skorygować pozycję bazy (jako baza rozumiemy w naszym wypadku nogi)).

---


## Jak poprawnie zgłosić błąd?

Jeśli powyższe rozwiązania nie pomogły, utwórz nowe zgłoszenie (Issue) w repozytorium. Dołącz do niego:

1.  **Pełne logi z terminala** (skopiuj tekst, nie rób zrzutów ekranu tekstu, jeśli to możliwe).
2.  **Kroki do reprodukcji** (co dokładnie wpisałeś, w jakiej kolejności).
3.  **Zrzut ekranu z Rviz/Foxglove** (jeśli problem dotyczy wizji lub ruchu).
4.  Informację, czy problem występuje w symulacji, czy na fizycznym robocie.

