<html><head></head><body><h1>Zautomatyzowana analiza afektywna</h1>
<h2>Streszczenie</h2>
<p>Dokument ten przedstawia kompleksową analizę dziedziny obliczeń afektywnych i zautomatyzowanej analizy twarzy (AFA), syntetyzując kluczowe postępy technologiczne, ramy teoretyczne, praktyczne zastosowania i implikacje etyczne w 2025 roku. Ekspresja twarzy, jako bogate źródło informacji o stanie emocjonalnym, intencjach i cechach demograficznych, stała się centralnym punktem zarówno dla nauk behawioralnych, jak i informatyki. Ewolucja tej dziedziny doprowadziła do powstania zaawansowanych systemów zdolnych do rozpoznawania, interpretowania i symulowania ludzkich emocji w czasie rzeczywistym.</p>

<p>Kluczowe wnioski obejmują przejście od prostych, kategorycznych modeli emocji (np. podstawowe emocje Ekmana) do bardziej złożonych modeli wymiarowych (walencja, pobudzenie) i deskryptywnych, które wykorzystują duże modele językowe (LLM) do generowania niuansowych opisów stanów afektywnych. Współczesne systemy opierają się na fuzji danych multimodalnych, łącząc analizę wizualną (ekspresje twarzy, mikromimika), wokalną (prozodia mowy) i tekstową, co znacząco przewyższa dokładność podejść jednomodalnych. Coraz większe znaczenie zyskują również obiektywne sygnały fizjologiczne, takie jak EEG, EKG i GSR, analizowane za pomocą hybrydowych architektur głębokiego uczenia, takich jak model CNN-BiLSTM-Transformer z mechanizmem uwagi, osiągający dokładność do 89,5% w benchmarkowych zbiorach danych.</p>

<p>Praktyczne wdrożenie tych systemów w czasie rzeczywistym jest możliwe dzięki architekturze Edge AI, która przenosi przetwarzanie danych na urządzenia brzegowe, minimalizując opóźnienia. Platformy takie jak Rockchip RK3588 i NVIDIA Jetson, wraz z narzędziami do kwantyzacji i optymalizacji modeli (np. RKNN Toolkit), umożliwiają działanie złożonych algorytmów na urządzeniach o ograniczonych zasobach. Zastosowania obejmują monitorowanie zdrowia psychicznego, zwiększanie bezpieczeństwa w motoryzacji, tworzenie adaptacyjnych gier wideo oraz rozwój robotyki społecznej. Równocześnie dynamiczny rozwój technologii spotkał się z reakcją regulacyjną, w szczególności w postaci Aktu o sztucznej inteligencji UE, który od 2025 roku wprowadza surowe zakazy stosowania systemów rozpoznawania emocji w miejscach pracy i instytucjach edukacyjnych, jednocześnie definiując wąskie wyjątki dla zastosowań medycznych i związanych z bezpieczeństwem.</p>

![emocje2](https://github.com/user-attachments/assets/3a6b651a-2f0c-4375-8c04-fcafbaa0d758)


<h2>Wprowadzenie do obliczeń afektywnych i zautomatyzowanej analizy twarzy</h2>
<p>Obliczenia afektywne, zdefiniowane jako interdyscyplinarna dziedzina zajmująca się systemami, które potrafią rozpoznawać, interpretować, przetwarzać i symulować ludzkie emocje, stanowią obecnie kluczowy element globalnej infrastruktury sztucznej inteligencji. Dziedzina ta, zapoczątkowana przez dr Rosalind Picard w MIT Media Lab pod koniec lat 90., ewoluowała od teoretycznych podstaw do fundamentalnego komponentu interakcji człowiek-komputer (HCI). Twarz ludzka od dawna jest przedmiotem zainteresowania naukowców, ponieważ przekazuje bogactwo informacji o wieku, płci, tożsamości, a także o uczuciach i myślach danej osoby. Reguluje interakcje międzyludzkie, komunikuje uczucia i dostarcza wglądu w procesy neurologiczne i psychologiczne.</p>
<p>Zainteresowanie informatyków analizą twarzy rozpoczęło się w latach 70. XX wieku, kiedy postrzegano ją jako potencjalny biometryczny identyfikator. W latach 90. skupiono się na wykorzystaniu wizji komputerowej do automatycznej analizy i syntezy ekspresji twarzy, co było możliwe dzięki opracowaniu w naukach behawioralnych szczegółowych systemów kodowania, takich jak Facial Action Coding System (FACS). Obecnie rynek technologii obliczeń afektywnych jest wyceniany na około 80,96 miliarda dolarów i przewiduje się, że do 2032 roku osiągnie wartość 375,56 miliarda dolarów, co świadczy o jego rosnącej integracji z sektorami takimi jak opieka zdrowotna, bezpieczeństwo motoryzacyjne i obsługa klienta.</p>

<h2>Ramy teoretyczne i modele pomiaru emocji</h2>
<p>Skuteczność systemów afektywnych zależy od zdolności do formalizowania ludzkich emocji w struktury, które maszyny mogą przetwarzać. W tym celu wykorzystuje się różne podejścia do pomiaru i klasyfikacji, zarówno oparte na obserwacji ludzkiej, jak i na modelach obliczeniowych.</p>

<h3>Metody pomiaru oparte na obserwatorze ludzkim</h3>
<p>Trzy główne podejścia do manualnego kodowania zachowań stanowią podstawę dla rozwoju zautomatyzowanych systemów:</p><ol>

<li><b>Pomiar oparty na komunikacie (Message-based):</b> Obserwatorzy dokonują inferencji na temat dyskretnych stanów emocjonalnych, takich jak "podstawowe emocje" zidentyfikowane przez Ekmana i innych (np. złość, smutek, strach, zdziwienie, wstręt). Podejście to zakłada, że twarz jest bezpośrednim "odczytem" emocji, co jest problematyczne, ponieważ znaczenie ekspresji jest silnie zależne od kontekstu. Ten sam wyraz twarzy może oznaczać triumf lub wściekłość, w zależności od sytuacji.</li>

<li><b>Pomiar oparty na znaku (Sign-based):</b> Zamiast interpretować emocje, to podejście skupia się na czysto opisowej analizie obserwowalnych zmian na twarzy. Najbardziej rozpowszechnioną metodą jest <b>Facial Action Coding System (FACS)</b>, który opisuje aktywność twarzy w kategoriach anatomicznie zdefiniowanych jednostek działania (Action Units, AU). System FACS, w zależności od wersji, definiuje od 33 do 44 jednostek AU, które mogą być kodowane binarnie (obecność/brak) lub na skali porządkowej (intensywność).</li>

<li><b>Pomiar wymiarowy (Dimensional):</b> W przeciwieństwie do podejść kategorycznych, które podkreślają różnice między emocjami, pomiar wymiarowy koncentruje się na ich podobieństwach. Emocje są mapowane na ciągłych osiach, najczęściej <b>walencji</b> (przyjemność-nieprzyjemność) i <b>pobudzenia</b> (aktywacja-senność). Takie podejście pozwala na bardziej szczegółowe przedstawienie intensywności emocji i jest mniej podatne na błędy subiektywne, ponieważ oceny wielu niezależnych obserwatorów mogą być agregowane w celu uzyskania wysoce wiarygodnych miar.</li></ol>

<h3>Ewolucja w modelach obliczeniowych</h3>
<p>Współczesne systemy afektywne często stosują podejście hybrydowe, wykorzystując metryki wymiarowe do śledzenia subtelnych zmian w intensywności emocji, a etykiety kategoryczne do raportowania zrozumiałego dla człowieka. Najnowszym trendem jest przejście w kierunku <b>deskryptywnego rozumienia emocji</b>. Wykorzystuje ono możliwości dużych modeli językowych (LLM) do generowania niuansowych, opisowych interpretacji stanów emocjonalnych, które wykraczają poza pojedyncze etykiety, np. "niespokojny, ale zdeterminowany".</p><p>Dodatkowo, zaawansowane modele uwzględniają złożoność czasową emocji, analizując dane w różnych oknach czasowych, aby odróżnić chwilowe reakcje od trwałych nastrojów.</p>

Okno Czasowe | Czas trwania | Korelat biologiczny/poznawczy | Cel obliczeniowy
-- | -- | -- | --
Krótkoterminowe | 0.5 – 2.0 s | Mikromimika, reakcja na zaskoczenie | Szybkie ruchy mięśni, skoki tonu
Średnioterminowe | 2.0 – 10.0 s | Kontekstualne reakcje emocjonalne | Jednostki działania twarzy, zmiany prozodyczne
Długoterminowe | 10.0 – 60.0 s+ | Stany nastroju i regulacja emocjonalna | Zmiany bazowych sygnałów fizjologicznych, trendy nastroju

<h3>Zautomatyzowana analiza twarzy i systemy multimodalne</h3>
<p>Zautomatyzowana analiza twarzy (AFA) ma na celu automatyczne wykrywanie i interpretowanie ekspresji przy użyciu algorytmów komputerowych. Proces ten jest złożony i obejmuje kilka kluczowych etapów, a jego skuteczność znacznie wzrasta dzięki integracji z innymi modalnościami danych.</p>

<h4>Potok przetwarzania w systemach AFA</h4>
<p>Typowy system AFA działa według następującego schematu:</p>
<ol>
   <li>Wykrywanie i śledzenie twarzy: Lokalizacja twarzy w obrazie lub klatce wideo (np. przy użyciu detektora Violi-Jonesa), a następnie śledzenie kluczowych punktów (np. kącików oczu, ust) za pomocą technik takich jak Aktywne Modele Wyglądu (AAM) lub Ograniczone Modele Lokalne (CLM).</li>
   <li>2. Rejestracja: Normalizacja obrazu twarzy do kanonicznego rozmiaru i orientacji w celu usunięcia zmienności wynikającej z pozycji i rotacji głowy.</li>
   <li>3. Ekstrakcja cech: Wydobycie informacji opisujących ekspresję. Cechy te dzielą się na trzy główne kategorie:
      ◦ Geometryczne: Oparte na lokalizacji i przemieszczeniach punktów charakterystycznych na twarzy (np. brwi, oczy).
      ◦ Wyglądu (Appearance): Reprezentują zmiany w teksturze skóry, takie jak zmarszczki, bruzdy i fałdy. Do ich opisu wykorzystuje się techniki takie jak sploty Gabora, HOG czy SIFT.
      ◦ Ruchu: Opisują dynamikę ekspresji, wykorzystując np. przepływ optyczny lub obrazy historii ruchu (MHI).</li>
   <li>4. Uczenie maszynowe: Klasyfikacja lub regresja na podstawie wyekstrahowanych cech. Wczesne systemy wykorzystywały sieci neuronowe, podczas gdy nowsze opierają się na maszynach wektorów nośnych (SVM) do klasyfikacji statycznej oraz na ukrytych modelach Markowa (HMM) i dynamicznych sieciach bayesowskich do modelowania czasowego.</li></ol>

<h4>Fuzja Multimodalna: trzy filary percepcji</h4>
<p>Badania jednoznacznie wskazują, że systemy multimodalne, integrujące różne źródła danych, osiągają znacznie wyższą dokładność niż te oparte tylko na jednej modalności. W 2025 roku standardem jest fuzja trzech głównych filarów:</p>

1. Analiza Tekstualna (TER): Wykorzystuje sieci neuronowe (RNN, LSTM) do analizy semantycznej i kontekstowej tekstu, co jest kluczowe dla wykrywania sarkazmu i emocji niejawnych.
2. Analiza Akustyczna: Koncentruje się na cechach paralingwistycznych mowy (ton, głośność, rytm). Nowoczesne modele językowo-mówione (SLM), takie jak EVI 3 firmy Hume AI, przetwarzają sygnał akustyczny i treść językową w jednym, zunifikowanym modelu, co pozwala na analizę interakcji między słowami a sposobem ich wypowiadania.
3. Analiza Wizualna: Używa splotowych sieci neuronowych (CNN) do mapowania punktów charakterystycznych twarzy i monitorowania grup mięśni. Zaawansowane modele potrafią wykrywać mikromimikę – mimowolne, ułamki sekundy trwające ruchy twarzy, które ujawniają prawdziwe emocje.

</h3>Sygnały fizjologiczne: bezpośrednie okno na emocje</h3>
<p>Integracja sygnałów fizjologicznych oferuje obiektywny wgląd w stany afektywne, ponieważ są one mniej podatne na świadomą manipulację. Najczęściej wykorzystywane sygnały to:</p>
<ul>
<li>Elektroencefalografia (EEG): Monitoruje aktywność mózgu, dostarczając informacji o stanach poznawczych, takich jak skupienie, frustracja i zaangażowanie.</li>
<li>Reakcja skórno-galwaniczna (GSR): Mierzy przewodnictwo skóry, które wzrasta wraz z aktywnością gruczołów potowych, co jest wiarygodnym wskaźnikiem pobudzenia emocjonalnego.</li>
<li>Fotopletyzmografia (PPG) / Elektrokardiografia (EKG): Śledzi zmienność rytmu serca, co pozwala na ocenę poziomu stresu.
Zaawansowane Architektury Głębokiego Uczenia</li></ul>

Postęp w dziedzinie obliczeń afektywnych jest nierozerwalnie związany z rozwojem zaawansowanych architektur głębokiego uczenia, zdolnych do przetwarzania złożonych, multimodalnych i czasowych danych.

<h4>Model CNN-BiLSTM-Transformer z Mechanizmem Uwagi</h4>
<p>Jedną z dominujących architektur w 2025 roku jest hybrydowy model łączący zalety kilku sieci neuronowych w celu kompleksowej analizy sygnałów fizjologicznych:</p>
<ul>
<li><b>Splotowe Sieci Neuronowe (CNN)</b>: Służą do ekstrakcji cech przestrzennych z surowych sygnałów (np. map elektrod EEG).</li>
<li><b>Dwukierunkowe Sieci LSTM (BiLSTM)</b>: Modelują zależności czasowe, przetwarzając dane sekwencyjne zarówno w przód, jak i w tył, co pozwala na uwzględnienie kontekstu przeszłego i przyszłego.</li>
<li><b>Koder Transformer</b>: Wykorzystuje mechanizm samo-uwagi (self-attention) do wychwytywania długodystansowych zależności w danych szeregów czasowych, co jest kluczowe dla zrozumienia zmian emocjonalnych w dłuższych okresach.</li>
<li><b>Fuzja oparta na uwadze (Attention-based Fusion)</b>: Zamiast prostej konkatenacji cech z różnych modalności, mechanizm uwagi dynamicznie przypisuje wagi do poszczególnych sygnałów (np. EEG, EKG, GSR, EMG) w zależności od ich istotności dla danego zadania klasyfikacyjnego.
Podejście to zostało zwalidowane na publicznie dostępnych zbiorach danych, takich jak DEAP i AMIGOS, osiągając dokładność klasyfikacji odpowiednio 88,2% i 89,5%. Wyniki te znacząco przewyższają tradycyjne metody uczenia maszynowego (SVM, Random Forest) oraz prostsze modele głębokiego uczenia (np. CNN-LSTM).</li></ul>

<h3>Zwrot generatywny i duże modele językowe (LLM)</h3>
<p>Najbardziej transformacyjnym postępem jest integracja multimodalnych dużych modeli językowych (MLLM), która zmienia paradygmat z zadań dyskryminacyjnych (przypisywanie etykiet) na złożone rozumienie emocji (generowanie wyjaśnień).</p>
<ul>
<li>AffectGPT: Jest to czołowy model w tym paradygmacie, który integruje cechy audio i wideo z danymi tekstowymi na wczesnym etapie przetwarzania, umożliwiając modelowi rozumowanie na temat sygnałów niewerbalnych w ramach jego silnika językowego.</li>
<li>Hume AI EVI 3: Stanowi kamień milowy w empatycznej interakcji w czasie rzeczywistym. Jest to model mowa-do-mowy, który potrafi odpowiadać z naturalną, ekspresyjną mową w czasie krótszym niż 300 ms. Jego styl mówienia i osobowość mogą być kontrolowane za pomocą prostych instrukcji tekstowych.</li></ul>
<p></p>


![emocje](https://github.com/user-attachments/assets/0c8e659c-b250-49af-aca9-f05315983971)

<h2>Infrastruktura dla czasu rzeczywistego: Edge AI</h2>
<p>Wdrożenie systemów afektywnych w aplikacjach wymagających
natychmiastowej reakcji, takich jak autonomiczne pojazdy czy
robotyka, jest uzależnione od minimalizacji opóźnień. Odpowiedzią
na to wyzwanie jest <b>Edge AI</b>, czyli przetwarzanie danych
bezpośrednio na urządzeniu końcowym.</p>

<h3>Wymagania i sprzęt dla Edge AI</h3>

Lokalizacja Przetwarzania | Docelowe Opóźnienie | Przykładowe Zastosowanie | Przykład Sprzętu
-- | -- | -- | --
U źródła (Edge) | 1 – 10 ms | Pojazdy autonomiczne, Robotyka | NVIDIA Jetson Orin, Rockchip RK3588
Lokalny hub (Fog) | 10 – 100 ms | Inteligentny dom, Fabryka przemysłowa | Bramy brzegowe (Edge Gateways)
Zdalnie (Chmura) | 100 ms – 2 s+ | Długoterminowa analityka nastroju | Scentralizowane centra danych

<p>Aby sprostać tym wymaganiom, modele muszą być optymalizowane za pomocą technik takich jak kwantyzacja. Platformy sprzętowe, jak <b>Khadas Edge2</b> z procesorem <b>Rockchip RK3588</b>, oferują dedykowane jednostki przetwarzania neuronowego (NPU) z natywnym wsparciem dla modeli o niższej precyzji (INT8, FP16) oraz niskim zużyciem energii (5-10 W), co czyni je idealnym rozwiązaniem dla zastosowań brzegowych.</p>

<h3>Oprogramowanie i narzędzia</h3>
<p>Wdrożenie na urządzeniach brzegowych jest wspierane przez specjalistyczne zestawy narzędzi:</p><ul><li><b>RKNN Toolkit:</b> Umożliwia konwersję modeli z popularnych frameworków (PyTorch, TensorFlow) do formatu działającego natywnie na NPU Rockchip.</li><li><b>RKNN Model Zoo:</b> Zbiór wstępnie wytrenowanych modeli zoptymalizowanych pod kątem platformy Rockchip.</li><li><b>NVIDIA DeepStream / Intel OpenVINO:</b> Dominujące frameworki do tworzenia potoków przetwarzania w czasie rzeczywistym, które integrują wiele strumieni danych (wideo, audio) z algorytmami AI.</li></ul>

<h2>Zastosowania i wpływ społeczny</h2>
<p>Technologie afektywne znajdują coraz szersze zastosowanie w różnych dziedzinach, wpływając na interakcje międzyludzkie i sposób funkcjonowania systemów.</p><ul>
<li><b>Opieka zdrowotna:</b> Monitorowanie zdrowia psychicznego (np. chatbot Woebot, który redukuje objawy lęku o 35% w ciągu czterech tygodni), wykrywanie bólu fizycznego, wczesne ostrzeganie przed epizodami depresyjnymi.</li><li><b>Bezpieczeństwo motoryzacyjne:</b> Systemy w pojazdach monitorują kierowców pod kątem zmęczenia, stresu i rozproszenia uwagi, wykorzystując zarówno sygnały wizualne, jak i fizjologiczne.</li>
<li><b>Gry i media interaktywne:</b> Algorytmy AI dostosowują poziom trudności gry w czasie rzeczywistym w oparciu o reakcje emocjonalne gracza, a postacie niezależne (NPC) prowadzą bardziej realistyczne dialogi.</li>
<li><b>Robotyka społeczna:</b> Roboty takie jak Ameca i Sophia są wyposażone w zdolności afektywne, aby funkcjonować w rolach opiekuńczych i obsłudze klienta, ucząc się nowych wskazówek społecznych przez obserwację.</li></ul>

<h2>Globalne zarządzanie etyczne: akt o Sztucznej Inteligencji UE</h2>
<p>Szybka ekspansja obliczeń afektywnych wywołała znaczące reakcje regulacyjne, z których najważniejszą jest <b>Akt o sztucznej inteligencji UE</b>, który wszedł w pełni w życie na przełomie 2024 i 2025 roku.</p>

<h3>Zakazy w Miejscach Pracy i Instytucjach Edukacyjnych</h3>
<p>Od 2 lutego 2025 roku Artykuł 5(1)(f) Aktu o AI <b>zakazuje</b> używania systemów AI do wnioskowania o emocjach osób fizycznych w następujących kontekstach:</p><ul>
<li><b>Miejsce pracy:</b> Obejmuje to zarówno rekrutację (zapobieganie stronniczości), jak i monitorowanie wydajności pracowników (np. poziomu stresu czy zaangażowania).</li>
<li><b>Instytucje edukacyjne:</b> Zakazane jest stosowanie systemów monitorujących zainteresowanie lub uwagę uczniów w klasach i na platformach e-learningowych.</li></ul>
<p>Naruszenia tych zakazów mogą skutkować karami w wysokości do 35 milionów euro lub siedmiu procent globalnego rocznego obrotu firmy.</p>

<h3>Dozwolone zastosowania i wyjątki</h3>
<p>Akt przewiduje wąskie wyjątki, w których rozpoznawanie emocji jest dozwolone ze względów <b>medycznych lub bezpieczeństwa</b>:</p>
<ul><li><b>Narzędzia diagnostyki medycznej:</b> Systemy używane w warunkach klinicznych do celów terapeutycznych są wyłączone spod zakazu.</li>
<li><b>Infrastruktura krytyczna dla bezpieczeństwa:</b> Dozwolone jest stosowanie AI do wykrywania zmęczenia pilotów lub rozproszenia kierowców w transporcie komercyjnym.</li>
<li><b>Marketing komercyjny:</b> Chatboty wykrywające emocje klientów w handlu detalicznym są generalnie dozwolone, pod warunkiem zgodności z wymogami przejrzystości i ochrony danych.</li></ul>

<h2>Perspektywy na przyszłość (2025–2034)</h2>
<p>W nadchodzącej dekadzie oczekuje się dalszego rozwoju obliczeń afektywnych w kilku kluczowych obszarach:</p>
<ul>
<li><b>Neuro-symboliczna AI:</b> Integracja rozumowania symbolicznego z modelami neuronowymi w celu poprawy długoterminowego rozumienia kontekstu emocjonalnego użytkownika.</li>
<li><b>Ubezpieczenie od halucynacji:</b> W miarę centralizacji generatywnej AI afektywnej, mogą pojawić się oferty ubezpieczeniowe chroniące przed szkodami wynikającymi z nieprawidłowych ocen emocjonalnych przez AI.</li>
<li><b>Systemy samodoskonalące:</b> W przypadku pojawienia się ogólnej sztucznej inteligencji (AGI), systemy afektywne mogą uzyskać zdolność do autonomicznego generowania i udoskonalania własnych danych treningowych, co pozwoliłoby im adaptować się do kulturowych zmian w ekspresji emocjonalnej bez interwencji człowieka.</li></ul></body></html>

<h2>Porównanie modeli rozpoznawania emocji i ich parametrów</h2>

Model | Typ danych | Zastosowanie | Dokładność (%) | Architektura | Rozmiar/Precyzja (Inferred)
-- | -- | -- | -- | -- | --
EmotionTFN (Emotion-Multi-Scale Temporal Fusion Network) | Multimodalne (EEG, PPG, GSR, Obraz, Dźwięk) | Monitorowanie opieki zdrowotnej, inteligentne domy, interakcja człowiek-komputer (IoT) | 94.2% (zbiór MELD) | Hierarchiczna uwaga czasowa (HTA-CMRE), 1D CNN, Dilated Convolutions, Self-attention | Skalibrowane pod urządzenia IoT (Jetson Xavier NX), opóźnienie <200 ms, 8-bitowa kwantyzacja
Attention-Based CNN-BiLSTM-Transformer | Sygnały fizjologiczne (EEG, EKG, GSR, EMG) | Opieka zdrowotna, zarządzanie zdrowiem psychicznym, interakcja człowiek-komputer | 88.2% (DEAP), 89.5% (AMIGOS) | CNN (przestrzenna), BiLSTM (czasowa), Transformer (zależności dalekiego zasięgu) | Wysoka precyzja obliczeniowa (FP32/Mixed), framework PyTorch/TensorFlow
MemoCMT | Multimodalne (Obraz, Dźwięk, Tekst) | Rozpoznawanie emocji w konwersacjach | 82.3% (zbiór CMU-MOSEI) | Cross-Modal Transformer | Zoptymalizowany pod kątem fuzji cech multimodalnych
JOYFUL | Multimodalne (Dźwięk, Obraz, Tekst) | Social AI, analiza dialogów | 81.2% (F1-macro na MELD) | Graph Contrastive Learning + Transformer | Średni rozmiar, fuzja na poziomie cech pośrednich (mid-level)
Wear-BioNet | Sygnały fizjologiczne (Tętno, EDA, Akcelerometr) | Urządzenia noszone (Wearables), śledzenie stresu | 84.5% (zbiór WESAD) | Ensemble CNN-GRU (późna fuzja) | Lekki model dedykowany dla urządzeń brzegowych (Edge)
TMNet | Bimodalne (EEG, Mowa) | Analiza afektywna oparta na sygnałach mózgowych i głosie | 88.7% (zbiór SEED-IV) | Cross-modal Transformer | Zoptymalizowany pod kątem korelacji EEG-Mowa
Edge-MER | Bimodalne (Twarz, Dźwięk) | Aplikacje czasu rzeczywistego na urządzeniach mobilnych | 79.4% (zbiór RAVDESS) | Lekki CNN-LSTM | Bardzo niski pobór mocy, optymalizacja pod opóźnienia
DAF-MHSCA | Obraz (Twarz) | Rozpoznawanie ekspresji twarzy (FER) w rzeczywistych warunkach, medycyna, bezpieczeństwo kierowców | 92.49% (RAF-DB), 67.72% (AffectNet-7), 74.33% (FER2013) | ResNet18 backbone + Adaptive Feature Calibration (AFC) + Directional Attention Fusion (DAF) + Multi-Head Spatial-Channel Attention (MHSCA) | 16.5 MB / FP16/FP32
FedMultiEmo (Federated CNN) | Multimodalne (Obrazy twarzy + Sygnały fizjologiczne: tętno, EDA, temperatura skóry) | Monitorowanie emocji kierowcy w czasie rzeczywistym, systemy ADAS | 87.0% (Fuzja), 77.0% (Wizualny), 74.0% (Fizjologiczny) | CNN (Wizja) + Random Forest (Fizjologia) z fuzją na poziomie decyzji (Majority Voting) | < 200 MB RAM na klienta / INT8/FP16
Raven (Tavus API) | Multimodalne (Wideo, mowa, język ciała) | Konwersacyjny interfejs wideo, obsługa klienta, sprzedaż, marketing, zdrowie psychiczne | Brak danych (SOTA) | Raven perception model (Kontekstualna percepcja w czasie rzeczywistym) | Wysoka (Cloud API/Edge)
MFER | Obraz (Twarz) | Analiza afektywna, rozpoznawanie emocji w dziczy | 92.08% (RAF-DB), 67.06% (AffectNet-7), 73.45% (FER2013) | Multiscale Facial Expression Recognition (Dynamic Global & Static Local Attention) | Średni / FP32
DDAMFN | Obraz (Twarz) | Rozpoznawanie emocji w warunkach nieograniczonych | 91.35% (RAF-DB), 67.03% (AffectNet-7) | Dual-Directional Attention Mixed Feature Network | Brak danych w źródle
AffectGPT | Wideo, Audio, Tekst (Multimodalne) | Generatywne rozumienie emocji, interpretowalna analiza afektywna | 57.36% (S1 na MER-FG) | Multimodal Large Language Model (MLLM) z mechanizmem pre-fuzji | 7B parametrów / BF16/INT4
EmotionTFN | Multimodalne | Systemy multimodalne czasu rzeczywistego | Brak danych w źródle | Hierarchical Temporal Attention (HTA) | Średni / FP16
AlexNet Variant | Obraz (AffectNet) | Mobilne/Webowe rozpoznawanie emocji w czasie rzeczywistym | 55.09% (AffectNet-8) | Lightweight CNN (AlexNet variant) | Mały / INT8/FP16
Combined CNN-RNN | Wideo | Rozpoznawanie emocji w sekwencjach wideo (Valence/Arousal) | 0.45 RMSE / 0.39 CCC (Arousal na Aff-Wild2) | CNN Feature Extractor + GRU (3 warstwy) | Mała liczba parametrów / FP32
AffectNet+ | Obraz (wyraz twarzy) | Analiza ekspresji twarzy w systemach edukacyjnych | 90.4 | Głębokie sieci neuronowe (Deep Neural Networks) | Precyzja zmiennoprzecinkowa (FP32/FP16)
EVI 3 (Hume AI) | Multimodalny (mowa, tekst) | Interfejsy głosowe, robotyka, edukacja | Brak danych w źródle | Speech-to-speech (SLM), integracja z Claude 4/Gemini | Opóźnienie poniżej 300ms, model zoptymalizowany pod kątem przepustowości
EMOE | Multimodalny (obraz, akustyka, język) | Rozpoznawanie emocji (MER) i intencji (MIR) | Brak danych w źródle (SOTA) | Mixture of Modality Experts, Unimodal Distillation | Wymaga akceleracji GPU/NPU dla multimodalnej fuzji
CNN-BiLSTM-Transformer | Sygnały fizjologiczne (EEG, GSR, PPG) | Monitorowanie stanów poznawczych i emocjonalnych | 88.2 (DEAP), 89.5 (AMIGOS) | CNN, BiLSTM, Transformer (z mechanizmem Attention) | Przetwarzanie sygnałów w czasie rzeczywistym na urządzeniach wearable
ArcFace (na AffectNet) | Obraz (twarz) | Rozpoznawanie 8 klas emocji | 87.6 | ArcFace | Wysokie zapotrzebowanie na zasoby obliczeniowe
Poria et al. (2015) Model | Tekst, dźwięk, wideo | Klasyfikacja emocji w AIEd | 87.95 | Głębokie sieci neuronowe (Deep Neural Networks) | Wysokie wymagania sprzętowe i zapotrzebowanie na dane
AffectGPT | Multimodalny (audio, wideo, tekst) | Złożone rozumienie emocji i generowanie wyjaśnień | Brak danych w źródle | Multimodal Large Language Model (MLLM) | Wymaga dużej pamięci VRAM (oparty na architekturze GPT)
Scaleddown EfficientNet | Obraz (twarz) | Systemy o ograniczonych zasobach | 61.3 | EfficientNet (skalowana w dół) | Zoptymalizowany pod kątem procesorów mobilnych/edge
ResNet50 (Video CNN) | Wideo | Rozpoznawanie emocji w robotyce społecznej | 76 | ResNet50 | 2.5M parametrów
C3D | Wideo | Aplikacje robotyczne (kompaktowy rozmiar) | 76 | C3D | 0.33M parametrów

<h2>Dodatki</h2>
Podcast

[Komputery_czytają_emocje.mp3](https://github.com/user-attachments/files/25162097/Komputery_czytaja_emocje.mp3)

Prezentacja

[Affective_AI_Convergence_2025.pdf](https://github.com/user-attachments/files/25162111/Affective_AI_Convergence_2025.pdf)

[AI_Vision_Zdrowie_Psychiczne.pdf](https://github.com/user-attachments/files/25161880/AI_Vision_Zdrowie_Psychiczne.pdf)
