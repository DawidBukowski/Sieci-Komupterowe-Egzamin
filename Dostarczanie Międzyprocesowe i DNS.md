---
tags: [dns, gniazda, porty, klient_serwer, resolver, egzamin]
---

# Dostarczanie Międzyprocesowe i DNS

## Definicja / Zasada działania
Dostarczanie międzyprocesowe w sieciach IP odbywa się za pomocą **gniazd (sockets)**. Gniazdo to logiczny punkt końcowy komunikacji jednoznacznie definiowany przez **czwórkę identyfikatorów**:
1. Źródłowy adres IP
2. Docelowy adres IP
3. Źródłowy port transportowy
4. Docelowy port transportowy

### Zakresy portów:
- **Porty dobrze znane (Well-known):** 0 – 1023 (przypisane do standardowych usług, np. HTTP 80, HTTPS 443, DNS 53).
- **Porty zarejestrowane:** 1024 – 49151.
- **Porty dynamiczne/prywatne:** 49152 – 65535.

### DNS (Domain Name System):
Usługa zamiany nazw domenowych (np. `google.com`) na adresy IP. Działa w modelu klient-serwer na porcie **53 UDP** (lub TCP przy transferze stref).
- **Zapytania rekursywne:** Serwer DNS zobowiązuje się do pełnego odpytania innych serwerów i zwrócenia klientowi gotowego adresu IP.
- **Zapytania iteracyjne:** Serwer DNS zwraca klientowi adres innego serwera, który może znać odpowiedź, a klient (resolver) sam kontynuuje odpytywanie.
- **Odpowiedź autorytatywna:** Pochodzi bezpośrednio z serwera, który jest zarządcą danej strefy DNS.
- **Odpowiedź nieautorytatywna:** Pochodzi z pamięci podręcznej (cache) innego serwera DNS.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Modele: [[Model ISO-OSI vs TCP-IP]]
- Transport: [[Protokół TCP]], [[Protokół UDP]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Identyfikatory gniazda:** Aby procesy mogły rozmawiać, system potrzebuje dokładnie **czterech** parametrów (2x IP + 2x Port). Zapamiętaj tę liczbę!
> 2. **DNS resolver:** Klient odwzorowania (DNS resolver) to program działający na komputerze użytkownika, który wysyła zapytania w celu uzyskania IP dla aplikacji (np. przeglądarki).
> 3. **Struktura DNS:** Przestrzeń nazw DNS ma strukturę **drzewa otwartego** (hierarchiczną), a nie *grafu zamkniętego*!

## Przykładowe pytanie z bazy
**Pytanie:** W jakim zakresie zdefiniowano tzw. dobrze znane numery portów (Well-known ports)?
a) 0 – 1023
b) 1024 – 49151
c) 49152 – 65535
d) 0 – 123

**Poprawna odpowiedź:** **a)**
**Uzasadnienie:** Porty od 0 do 1023 są zarezerwowane dla powszechnych usług systemowych i kluczowych protokołów sieciowych, nadzorowanych przez organizację IANA.
