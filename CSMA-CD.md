---
tags: [dostęp_do_medium, csma_cd, kolizje, ethernet, egzamin]
---

# CSMA-CD

## Definicja / Zasada działania
**CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** to protokół dostępu do medium w sieciach Ethernet działających w trybie półdupleksu (half-duplex). 
1. **Carrier Sense:** Stacja nasłuchuje medium. Jeśli jest wolne, rozpoczyna nadawanie.
2. **Multiple Access:** Wiele stacji ma równy dostęp do wspólnego medium.
3. **Collision Detection:** Jeśli dwie stacje zaczną nadawać jednocześnie, następuje kolizja. Stacje natychmiast przerywają nadawanie, wysyłają sygnał zagłuszający (jam signal) i czekają losowy czas (algorytm backoff) przed kolejną próbą.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Modele: [[Model ISO-OSI vs TCP-IP]]
- Podział L2: [[Podwarstwy MAC i LLC]]
- Eliminacja kolizji: [[Przełączanie w LAN]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Ograniczenie rozmiaru ramki:** W CSMA/CD kluczowe jest **ograniczenie minimalnego rozmiaru ramki** (64 bajty). Gdyby ramka była za krótka, stacja skończyłaby nadawanie zanim sygnał o kolizji wróciłby do niej, przez co nie wykryłaby błędu!
> 2. **Kolizja spóźniona (Late Collision):** To kolizja, która występuje po przesłaniu pierwszych 64 oktetów ramki. Karta sieciowa Ethernet **nie retransmituje** automatycznie ramki po kolizji spóźnionej! Wykrycie i retransmisja muszą zostać obsłużone przez warstwy wyższe (np. [[Protokół TCP]]).
> 3. **Brak priorytetów:** W algorytmie backoff żadnemu urządzeniu zaangażowanemu w kolizję **nie przysługuje** preferencyjny dostęp do medium. Każde losuje czas oczekiwania na nowo.
> 4. **Zależność od trybu:** CSMA/CD działa wyłącznie w trybie Half-Duplex. W trybie Full-Duplex (FDX) kolizje fizycznie nie mogą wystąpić.

## Przykładowe pytanie z bazy
**Pytanie:** W protokole CSMA/CD konieczne jest ograniczenie rozmiaru:
a) sygnału
b) ramki
c) stacji nadającej
d) kolizji

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Ograniczenie minimalnego rozmiaru ramki do 64 bajtów gwarantuje, że nadajnik będzie transmitował wystarczająco długo, aby wykryć kolizję w najdalszym punkcie kolizyjnym sieci (okno kolizyjne).
