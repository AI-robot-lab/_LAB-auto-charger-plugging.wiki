# Protokół bezpieczeństwa i sprzęt

Praca z robotem humanoidalnym niesie ryzyko uszkodzenia sprzętu lub otoczenia. Jako student/badacz jesteś zobowiązany do przestrzegania poniższych zasad.

## Krytyczne zasady bezpieczeństwa

---
1.  **E-Stop (wyłącznik awaryjny):**
    Pilot sterowania musi znajdować się zawsze w ręku operatora. W przypadku utraty stabilności lub nieplanowanego ruchu robota – natychmiast wciśnij przycisk awaryjny.

2.  **Strefa bezpieczna:**
    Zachowaj dystans minimum 2 metry od robota podczas testów manipulacji. Nie próbuj łapać przewracającego się robota – jest ciężki i posiada silne serwomechanizmy, które mogą spowodować uraz.

3.  **Zarządzanie baterią:**
    Nie rozpoczynaj misji, jeśli napięcie baterii jest poniżej 20%. Podczas prac deweloperskich (bez chodzenia) zaleca się korzystanie z zasilania zewnętrznego.

---

## Kalibracja robota G1
Przed uruchomieniem węzła `manipulation_node` należy wykonać procedury kalibracyjne:

1.  **Zero Calibration:** Wykonaj kalibrację zerową wszystkich stawów zgodnie z instrukcją producenta Unitree.
2.  **Hand-Eye Calibration:** Jeśli pozycja kamery względem chwytaka uległa zmianie, należy przeprowadzić ponowną kalibrację, aby robot mógł poprawnie sięgać po przedmioty.

[Unitree_G1.mp3](https://github.com/user-attachments/files/25161843/Unitree_G1.mp3)

