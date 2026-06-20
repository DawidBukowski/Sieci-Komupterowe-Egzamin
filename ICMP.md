---
tags: [icmp, ping, traceroute, warstwa_3, błędy, egzamin]
---

# ICMP

## Definicja / Zasada działania
**ICMP (Internet Control Message Protocol)** to protokół warstwy sieciowej służący do przesyłania informacji diagnostycznych oraz komunikatów o błędach w sieci IP. Wiadomości ICMP są enkapsulowane bezpośrednio w pakietach IP.

### Kluczowe typy wiadomości ICMP:
- **Typ 8:** Echo Request (Żądanie echa) – używane przez narzędzie `ping`.
- **Typ 0:** Echo Reply (Odpowiedź na żądanie echa) – odesłanie odpowiedzi przez pingowany host.
- **Typ 3:** Destination Unreachable (Cel nieosiągalny) – wysyłane przez router/host, gdy nie można dostarczyć pakietu.
- **Typ 11:** Time Exceeded (Czas życia pakietu przekroczony) – wysyłane przez router, gdy pole TTL w nagłówku IP spadnie do 0. Na tym mechanizmie opiera się działanie narzędzia `traceroute`.
- **Typ 4:** Source Quench (Tłumienie źródła) – historyczna wiadomość, za pomocą której przeciążony router prosił nadawcę o zmniejszenie tempa wysyłania pakietów.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Warstwa 3: [[Adresacja IPv4]], [[Routing - Podstawy]]
- Transport: [[Protokół TCP]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Przynależność do warstwy:** ICMP działa w **warstwie sieciowej (warstwa 3)** modelu ISO/OSI, a nie transportowej czy sesji, mimo że generuje raporty dla wyższych warstw!
> 2. **Wymóg implementacji:** Wszystkie hosty w stosie TCP/IP powinny obowiązkowo implementować protokół ICMP (Prawda).
> 3. **Traceroute i TTL:** Narzędzie `traceroute` wykrywa trasę wysyłając pakiety z kolejno zwiększanym TTL ($1, 2, 3...$). Każdy kolejny router odrzuca pakiet i odsyła wiadomość **ICMP Typ 11 (Time Exceeded)**, co pozwala poznać jego adres IP.
> 4. **Source Quench:** Pamiętaj, że Source Quench to historyczny mechanizm zapobiegania przeciążeniom. Współczesne systemy go ignorują (zastąpiony przez mechanizmy w TCP).

## Przykładowe pytanie z bazy
**Pytanie:** Która wiadomość ICMP wskazuje, że pole TTL pakietu przedawniło się i pakiet nie dotarł do celu?
a) Typ 0
b) Typ 3
c) Typ 8
d) Typ 11

**Poprawna odpowiedź:** **d)**
**Uzasadnienie:** Gdy router odbiera pakiet z TTL=1 i musi go przekazać dalej, zmniejsza TTL do 0, odrzuca pakiet i wysyła do nadawcy komunikat ICMP Typ 11 (Time Exceeded).
