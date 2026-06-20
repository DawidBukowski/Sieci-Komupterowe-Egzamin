---
tags: [tcp, warstwa_transportowa, handshake, okno_przesuwne, slow_start, ack, flagi, egzamin]
---

# Protokół TCP

## Definicja / Zasada działania
**TCP (Transmission Control Protocol)** to zorientowany połączeniowo, niezawodny protokół warstwy transportowej. Dzieli dane na segmenty, zapewnia ich dostarczenie w odpowiedniej kolejności, kontrolę przepływu oraz kontrolę przeciążeń.

### Kluczowe mechanizmy TCP:
- **3-way Handshake (Nawiązanie połączenia):** Klient wysyła segment z flagą **SYN** $\rightarrow$ Serwer odpowiada **SYN-ACK** $\rightarrow$ Klient odsyła **ACK**. Początkowe numery sekwencyjne (ISN) są generowane losowo.
- **Zwalnianie połączenia:** Odbywa się za pomocą flagi **FIN** (4-way handshake, zwalnianie jednostronne) lub flagi **RST** (natychmiastowe zerwanie połączenia).
- **Potwierdzenia skumulowane (Cumulative ACK):** Wartość pola ACK wskazuje na **kolejny bajt, którego oczekuje odbiorca**.
- **Sliding Window (Okno przesuwne):** Kontrola przepływu (Flow Control) chroniąca odbiorcę przed zasypaniem danymi. Rozmiar okna (Window Size) określa liczbę bajtów, jaką nadawca może wysłać przed otrzymaniem potwierdzenia ACK.
- **Wolny start (Slow Start):** Kontrola przeciążeń (Congestion Control). Rozmiar okna przeciążenia (cwnd) na początku **wzrasta wykładniczo** (1, 2, 4, 8 segmentów...) z każdym ACK, aż do osiągnięcia progu (ssthresh), po którym następuje wzrost liniowy (Congestion Avoidance).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Modele: [[Model ISO-OSI vs TCP-IP]]
- Alternatywa: [[Protokół UDP]]
- Adresowanie procesów: [[Dostarczanie Międzyprocesowe i DNS]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Co oznacza wartość ACK:** Zapamiętaj – pole ACK w TCP to **numer NASTĘPNEGO bajtu, na który oczekuje odbiorca**, a nie numer ostatnio odebranego bajtu! Jeśli stacja odebrała bajty 100-199, odsyła ACK=200.
> 2. **Wolny start rośnie wykładniczo:** W algorytmie Slow Start rozmiar okna rośnie **wykładniczo** (mimo nazwy "wolny start" wzrost jest bardzo szybki!). Liniowo rośnie dopiero w fazie unikania przeciążeń (Congestion Avoidance).
> 3. **Jednostka miary okna:** Szerokość okna przesuwnego jest mierzona w **bajtach** (oktetach), a nie w segmentach czy pakietach!
> 4. **Śmieszne tłumaczenie w bazie (Drzwi przesuwne):** W bazie pytań pojawia się podchwytliwe pytanie o to, jak TCP nie zapewnia niezawodności. Jedna z opcji to **"drzwi przesuwne"** (zamiast okna przesuwnego) – to pułapka językowa autora testu!
> 5. **Naddatek protokołowy:** Wadą TCP jest duży naddatek protokołowy (nagłówek min. 20 bajtów oraz konieczność przesyłania potwierdzeń ACK).

## Przykładowe pytanie z bazy
**Pytanie:** Co określa wartość pola ACK w nagłówku segmentu TCP?
a) Numer kolejnego bajtu, który odbiorca spodziewa się otrzymać.
b) Numer ostatnio poprawnie odebranego bajtu.
c) Rozmiar bufora odbiornika.
d) Sumę kontrolną danych segmentu.

**Poprawna odpowiedź:** **a)**
**Uzasadnienie:** TCP stosuje potwierdzenia skumulowane, wskazujące na oczekiwany następny bajt danych.
