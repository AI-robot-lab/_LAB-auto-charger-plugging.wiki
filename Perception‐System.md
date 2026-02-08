# System percepcji i analizy obrazu

Ta strona dokumentuje działanie pakietu `perception`. Moduł ten odpowiada za przetwarzanie danych wizyjnych w celu zlokalizowania uchwytu ładowarki (na stacji) oraz portu ładowania (w samochodzie). Całość logiki zaimplementowana jest w języku **Python** z wykorzystaniem bibliotek **OpenCV** oraz **PyTorch (YOLO)**.


## 1. Sprzęt i dane wejściowe (Hardware & Inputs)

Robot Unitree G1 wyposażony jest w zestaw kamer, które dostarczają dane do systemu ROS 2.

### Kamery wykorzystywane w projekcie
1.  **Kamera Główna (Head Camera)**
    *   **Typ:** RealSense D435i lub wbudowana Unitree Depth Camera.
    *   **Rola:** Globalna detekcja stacji ładowania i nawigacja podejściowa.
    *   **Topics:**
        *   RGB: `/camera/head/color/image_raw`
        *   Depth: `/camera/head/aligned_depth_to_color/image_raw`
        *   Camera Info: `/camera/head/camera_info` (niezbędne do rzutowania 2D->3D).

2.  **Kamera w Nadgarstku (Wrist Camera - opcjonalnie)**
    *   **Rola:** Precyzyjne naprowadzanie końcówki (End-Effector) w ostatniej fazie wkładania wtyczki.
    *   **Zaleta:** Eliminuje problem okluzji (zasłaniania widoku przez własne ramię robota).

---


***

## 2. Stos technologiczny (Tech Stack)

Do analizy obrazu wykorzystujemy następujące biblioteki Pythonowe

| Biblioteka | Wersja (zalecana) | Zastosowanie |
| :--- | :--- | :--- |
| **cv_bridge** | ROS 2 Humble | Konwersja wiadomości ROS (`sensor_msgs/Image`) na macierze NumPy (OpenCV). |
| **OpenCV (cv2)** | 4.x | Przetwarzanie wstępne (filtracja szumów, zmiana przestrzeni barw) oraz wizualizacja. |
| **Ultralytics YOLO** | v8 | Detekcja obiektów (Bounding Box) przy użyciu sieci neuronowych. |
| **NumPy** | Najnowsza | Obliczenia macierzowe i transformacje geometryczne. |
| **SciPy** | Najnowsza | Zaawansowane obliczenia przestrzenne (Rotation matrices). |

---


## 3. Potok przetwarzania (Processing Pipeline)

Analiza obrazu w systemie robotycznym to proces znacznie bardziej złożony niż samo uruchomienie sieci neuronowej. Poniżej przedstawiamy kompletny algorytm (Pipeline), który jest realizowany w pętli węzła `detector_node.py`.

### Krok A: Synchronizacja Czasowa (Time Synchronization)
**Problem:** Robot otrzymuje obraz kolorowy (RGB) i mapę głębi (Depth) na osobnych tematach ROS (`/topics`). Często przychodzą one z różnym opóźnieniem. Jeśli robot się porusza, nałożenie "starej" głębi na "nowy" obraz RGB spowoduje błędy (np. wykryjesz wtyczkę tam, gdzie jest już pusta ściana).

**Rozwiązanie:** Używamy mechanizmu `ApproximateTimeSynchronizer` z pakietu `message_filters`.
*   Buforuje on wiadomości z obu kamer.
*   Wydaje parę (RGB + Depth) tylko wtedy, gdy ich znaczniki czasu (Timestamps) są do siebie bardzo zbliżone (np. różnica < 0.05s).

### Krok B: Preprocessing (Wstępne przetwarzanie)
Zanim obraz trafi do sieci neuronowej, musi zostać przygotowany.
1.  **Format Conversion:** Zamiana z ROS Message na OpenCV Image (BGR8 dla koloru, 16UC1 dla głębi - milimetry).
2.  **Noise Reduction:** Nałożenie delikatnego rozmycia Gaussa (`cv2.GaussianBlur`), aby zredukować szum matrycy, co poprawia stabilność detekcji krawędzi.
3.  **Histogram Equalization (CLAHE):** Jeśli stacja ładowania jest w cieniu, używamy adaptacyjnego wyrównania histogramu, aby "wyciągnąć" szczegóły z ciemnych obszarów. Jest to kluczowe przy wykrywaniu czarnych portów ładowania na czarnych samochodach.

### Krok C: Wnioskowanie AI (Inference - YOLOv8)
Gotowy obraz trafia do modelu detekcji.
*   **Input:** Obraz RGB `(640, 480, 3)`.
*   **Model:** `yolov8n.pt` (wersja Nano dla szybkości) lub `yolov8s.pt` (Small dla lepszej precyzji).
*   **Output:** Lista obiektów zawierająca:
    *   `Class ID`: Co to jest? (0: Handle, 1: Port).
    *   `Confidence`: Jak pewny jest model? (np. 0.92).
    *   `BBox (Bounding Box)`: Ramka `[x_min, y_min, x_max, y_max]`.

> **💡 Pro Tip:** Odrzucamy detekcje z pewnością (`conf`) poniżej 0.6, aby uniknąć fałszywych alarmów (False Positives).


### Krok D: Ekstrakcja Punktu Centralnego (ROI Analysis)

Mając Bounding Box, musimy zdecydować, w który punkt celować.

1.  Obliczamy środek geometryczny ramki

    $$
    u_{center} = \frac{x_{min} + x_{max}}{2}, \quad v_{center} = \frac{y_{min} + y_{max}}{2}
    $$

2.  **Region of Interest (ROI):** Nie pobieramy głębi tylko z jednego piksela $(u, v)$, ponieważ może on być "martwy" (wartość 0) lub przekłamany (szum).

3.  **Median Filtering:** Pobieramy mały wycinek z mapy głębi (np. kwadrat 5x5 pikseli wokół środka) i obliczamy **medianę** (funkcja `np.nanmedian`). Ignorujemy wartości 0 i `NaN`. To daje nam solidną odległość $Z_{raw}$.

### Krok E: Rzutowanie 2D $\to$ 3D (Deprojection)
Teraz przekształcamy piksel $(u, v)$ i odległość $Z$ na punkt w przestrzeni 3D względem kamery. Używamy **Modelu Kamery Otworkowej (Pinhole Camera Model)**.

Dane potrzebne z tematu `camera_info` (Macierz Intrinsic $K$):
*   $f_x, f_y$: Ogniskowe (Focal Lengths).
*   $c_x, c_y$: Punkt główny (Principal Point / Optical Center).

Wzory:

$$
Z_{metric} = Z_{raw} / 1000.0 \quad (\text{konwersja mm na metry})
$$

$$
X_{cam} = \frac{(u_{center} - c_x) \cdot Z_{metric}}{f_x}
$$

$$
Y_{cam} = \frac{(v_{center} - c_y) \cdot Z_{metric}}{f_y}
$$

Wynik to wektor

$P_{cam} = [X_{cam}, Y_{cam}, Z_{metric}]$.


### Krok F: Transformacja Układów Współrzędnych (TF2)

Kamera "widzi" punkt względem siebie (np. "pół metra przed soczewką"). Robot musi wiedzieć, gdzie ten punkt jest względem jego stóp lub tułowia, aby zaplanować ruch.

Używamy biblioteki **TF2**, aby przeliczyć punkt:
*   **Source Frame:** `camera_color_optical_frame`
*   **Target Frame:** `base_link` (lub `torso_link`)

Operacja ta mnoży wektor $P_{cam}$ przez macierz transformacji robota w danej chwili.


### Krok G: Filtracja Czasowa (Temporal Smoothing)

Detekcja z klatki na klatkę może drgać (Jitter) o kilka milimetrów. Jeśli wyślemy takie dane bezpośrednio do ramienia robota, silniki będą wpadać w wibracje.

Stosujemy **Filtr Dolnoprzepustowy (Low-Pass Filter)** lub **Średnią Kroczącą (Moving Average)** na wyjściowym wektorze pozycji:

$$
P_{final} = \alpha \cdot P_{current} + (1 - \alpha) \cdot P_{previous}
$$


Gdzie $\alpha$ (np. 0.2) to współczynnik wygładzania. Mniejsza wartość = płynniejszy ruch, ale większe opóźnienie.


---

## 4. Przykłady implementacji (Code Snippets)

Poniżej znajdują się fragmenty kodu Python, które można znaleźć w `perception/src/detector_node.py`.


### Przykład 1: Odbiór obrazu i konwersja (ROS -> OpenCV)

```python
from cv_bridge import CvBridge
from sensor_msgs.msg import Image

class ImageProcessor(Node):
    def __init__(self):
        super().__init__('image_processor')
        self.bridge = CvBridge()
        self.sub = self.create_subscription(
            Image, 
            '/camera/color/image_raw', 
            self.listener_callback, 
            10
        )

    def listener_callback(self, data):
        try:
            # Konwersja na format BGR (standard OpenCV)
            cv_image = self.bridge.imgmsg_to_cv2(data, 'bgr8')
            self.process_image(cv_image)
        except Exception as e:
            self.get_logger().error(f'CV Bridge error: {e}')
```


### Przykład 2: Detekcja z użyciem YOLOv8

```python
from ultralytics import YOLO

# Ładowanie modelu (w __init__)
self.model = YOLO('path/to/best.pt')

def detect_objects(self, cv_image):
    # Inferencja na obrazie
    results = self.model(cv_image)
    
    for r in results:
        boxes = r.boxes
        for box in boxes:
            # Pobranie współrzędnych ramki
            x1, y1, x2, y2 = box.xyxy[0]
            confidence = box.conf[0]
            cls = int(box.cls[0])
            
            # Rysowanie na obrazie (dla debugowania)
            if confidence > 0.6:
                cv2.rectangle(cv_image, (int(x1), int(y1)), (int(x2), int(y2)), (0, 255, 0), 2)
                
    return cv_image
```

---

## 5. Wyzwania i Troubleshooting

Podczas pracy z wizją komputerową w robotyce, najczęściej napotkasz te problemy:


### 1. Oświetlenie i refleksy

*   **Problem:** Samochody są lakierowane i silnie odbijają światło. Kamery głębi (Depth) często zwracają `NaN` (brak danych) na czarnych lub błyszczących powierzchniach. Nawet błyszcząca podłoga będzie powodować błędy.
*   **Rozwiązanie:**
    *   Stosowanie filtrów polaryzacyjnych na obiektywie.
    *   Algorytmiczne uzupełnianie dziur w mapie głębi (Depth Inpainting).


### 2. Przesunięcie czasowe (Time Sync)

*   **Problem:** Robot rusza się szybko. Obraz RGB przychodzi z opóźnieniem względem mapy głębi.
*   **Rozwiązanie:** Używaj `message_filters.ApproximateTimeSynchronizer` w ROS 2, aby upewnić się, że przetwarzasz parę RGB+Depth z tego samego momentu.


### 3. Układy współrzędnych (frames)

*   **Problem:** Kamera podaje pozycję `(X, Y, Z)` względem soczewki kamery (`camera_link`), ale ramię robota potrzebuje pozycji względem tułowia (`torso_link`).
*   **Rozwiązanie:** Musisz użyć **TF2 (Transform Library)**, aby przeliczyć współrzędne:
    ```python
    # Pseudo-kod transformacji
    target_in_torso = tf_buffer.transform(target_in_camera, 'torso_link')
    ```


---

## 6. Kalibracja (Calibration)

Dla poprawnego działania systemu chwytania, wizja musi być idealnie zgrana z modelem robota.

1.  **Intrinsic Calibration:** Kalibracja samej kamery (macierz K, dystorsja). Zazwyczaj wykonana fabrycznie dla RealSense.
2.  **Extrinsic Calibration (Hand-Eye):** Wyznaczanie transformacji między kamerą a chwytakiem. W tym celu używamy planszy **ChArUco**. Procedura opisana jest w skrypcie `calibration/calibrate_hand_eye.py`.