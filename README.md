# Reglarea automată a nivelului – stand de laborator Festo

Proiect la disciplina **SCPC**: modelarea neliniară a unei instalații de nivel (pompă centrifugă + rezervor), identificarea procesului și proiectarea mai multor structuri de reglare automată în **MATLAB / Simulink**.

![Schema instalației în Simulink](imagini/sch_model_proces.png)

## Cuprins

- [Tema](#tema)
- [Date inițiale](#date-inițiale)
- [Structura proiectului](#structura-proiectului)
- [Cum se rulează](#cum-se-rulează)
- [Modelul procesului](#modelul-procesului)
- [Structuri de reglare](#structuri-de-reglare)
- [Rezultate](#rezultate)
- [Cerințe](#cerințe)

## Tema

Nivelul apei dintr-un rezervor alimentat de o pompă trebuie menținut la valoarea dorită, chiar dacă apar perturbații pe debitul de intrare (robinetul V101) sau pe debitul de ieșire (robinetul V112).

Etapele proiectului:

1. Dezvoltarea unui model neliniar pentru proces
2. Implementarea modelului în Simulink
3. Identificarea funcției de transfer a procesului
4. Calcularea și implementarea unui regulator PI
5. Introducerea perturbațiilor pe debitul de intrare și de ieșire
6. Structură de control de tip feed-forward
7. Structură de control de tip cascadă
8. Structură combinată: cascadă + feed-forward

## Date inițiale

| Semnificație | Notație | Valoare | Unitate |
|---|:-:|:-:|:-:|
| Suprafața bazinului | A | 332,5 | cm² |
| Coeficient caracteristică instalație | k | 0,035 | – |
| Coeficienți model pompă | k₁ / k₂ / k₃ | 0,624 / −0,015 / −0,0006 | – |
| Coeficient de curgere | C | 9 | – |

## Structura proiectului

| Fișier | Etapa | Ce conține |
|---|:-:|---|
| `parametri.m` | 1 | Datele inițiale și constantele pompei k₁₁, k₁₂, k₁₃ (rulat automat de fiecare model) |
| `BuclaDeschisa.slx` | 1–3 | Procesul fără regulator, pentru identificare |
| `ReglarePI.slx` | 4–5 | Reglare clasică cu regulator PI, cu perturbații |
| `FeedForward.slx` | 6 | Regulator PI + compensare feed-forward a debitului de ieșire |
| `IdentificareBuclaExterna.slx` | 7 | Experiment pentru modelul buclei externe din cascadă |
| `Cascada.slx` | 7 | Reglare în cascadă: buclă de nivel + buclă de debit |
| `CascadaFeedForward.slx` | 8 | Cascadă + feed-forward |
| `Documentatie_Proiect.pdf` / `.docx` | – | Documentația completă a proiectului |

## Cum se rulează

1. Se deschide oricare fișier `.slx` în MATLAB.
2. Se apasă **Run**. Parametrii din `parametri.m` se încarcă automat la pornirea simulării.
3. Rezultatele se văd în blocurile **Scope** (dublu-click pe ele).

Ordinea recomandată urmează etapele: `BuclaDeschisa` → `ReglarePI` → `FeedForward` → `IdentificareBuclaExterna` → `Cascada` → `CascadaFeedForward`.

Perturbațiile se modifică din subsistemul procesului:

- **Step** – perturbație pe debitul de intrare (de exemplu valoare finală −3 cm³/s);
- **Step1** – coeficientul de curgere C (perturbație pe debitul de ieșire, de exemplu 9 → 11).

## Modelul procesului

Subsistemul `model proces` este construit din ecuațiile fiecărui bloc al instalației:

| Bloc | Relație |
|---|---|
| Amplificator | u<sub>m</sub> = 2,2·u<sub>a</sub>, iar peste 8,1 V: u<sub>m</sub> = 2,2·u<sub>a</sub> + 5(u<sub>a</sub> − 8,1); saturație 0–22 V |
| Motor | k<sub>m</sub>n = u<sub>m</sub> − R<sub>m</sub>i<sub>m</sub>, R<sub>m</sub> = 3 Ω |
| Pompă | q = (k₂n + √(k₁₁n² − k₁₂h)) / k₁₃ |
| Randament | η = k<sub>η</sub>·u<sub>m</sub>·q, k<sub>η</sub> = 8·10⁻⁵ |
| Curent rotoric | i<sub>m</sub> = q(2h + kq²) / (10⁴·u<sub>m</sub>·η) |
| Rezervor | A·dh/dt = q<sub>i</sub> − C√h |
| Filtru | H(s) = 1/(s + 1), rupe bucla algebrică |
| Senzor de nivel | 1/3 V/cm |

Identificarea în jurul punctului de funcționare (u<sub>a</sub> = 5 V, h₀ = 10,5 cm, q₀ = 29,17 cm³/s) dă un proces de ordinul I:

**H<sub>P</sub>(s) = 1,67 / (160s + 1)**

![Răspunsul nivelului la o treaptă de 0,5 V](imagini/fig_3_3.png)

## Structuri de reglare

| Structură | Regulatoare |
|---|---|
| PI clasic | H<sub>R</sub>(s) = 2,395·(1 + 1/(160s)) |
| Feed-forward | PI + compensator static k = 0,1 |
| Cascadă – bucla internă (debit) | H<sub>R2</sub>(s) = 0,072·(1 + 1/(0,75s)) |
| Cascadă – bucla externă (nivel) | H<sub>R1</sub>(s) = 26·(1 + 1/(270s)) |

Toate regulatoarele sunt acordate prin impunerea unei comportări de ordinul I în buclă închisă (timp de răspuns 160 s pentru nivel și 4 s pentru bucla de debit).

<p align="center">
  <img src="imagini/sch_reglare_pi.png" width="48%" alt="Reglare PI">
  <img src="imagini/sch_cascada_ff.png" width="48%" alt="Cascadă și feed-forward">
</p>

## Rezultate

| Structură | Perturbație pe ieșire | Perturbație pe intrare |
|---|---|---|
| PI | rejectată lent (~800 s), nivelul scade la 12,47 cm | rejectată lent (~740 s) |
| PI + feed-forward | compensată aproape complet | la fel ca PI |
| Cascadă | rejectată lent | rejectată aproape instant |
| Cascadă + feed-forward | compensată aproape complet | rejectată aproape instant |

<p align="center">
  <img src="imagini/fig_3_7.png" width="48%" alt="PI – perturbație pe debitul de ieșire">
  <img src="imagini/fig_4_13.png" width="48%" alt="Cascadă + feed-forward – ambele perturbații">
</p>

*Stânga: regulator PI, perturbație pe ieșire la t = 250 s. Dreapta: cascadă + feed-forward, perturbații la t = 300 s (intrare) și t = 400 s (ieșire).*

## Cerințe

- MATLAB + Simulink (modelele sunt salvate în R2026a)
- Blocul *PID Controller* din biblioteca standard Simulink

## Bibliografie

- Îndrumătorul de proiect – *Reglarea automată a nivelului*
- I. Nașcu, R. De Keyser, I. Nașcu, T. Buzdugan, *Modeling and Simulation of a Level Control System*, IEEE AQTR 2010
- Festo Didactic – *Process Control System, Compact Workstation Manual*
