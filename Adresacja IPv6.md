---
tags: [ipv6, adresacja, anycast, multicast, kompresja, egzamin]
---

# Adresacja IPv6

## Definicja / Zasada działania
**IPv6** to nowa wersja protokołu IP stworzona w celu rozwiązania problemu wyczerpania adresów IPv4. Adresy IPv6 mają długość **128 bitów** i są zapisywane w systemie szesnastkowym, podzielone na 8 hekstetów rozdzielonych dwukropkami (np. `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).

### Zasady kompresji adresów:
1. **Pominięcie wiodących zer:** Zera na początku hekstetu można pominąć (np. `:0db8:` $\rightarrow$ `:db8:` lub `:0000:` $\rightarrow$ `:0:`).
2. **Podwójny dwukropek (`::`):** Jeden ciąg składający się wyłącznie z zer (jeden lub więcej hekstetów) można zastąpić symbolem `::`. Można to zrobić **tylko raz** w całym adresie!

### Typy adresów w IPv6:
- **Unicast:** Adres przypisany do pojedynczego interfejsu (one-to-one).
- **Multicast:** Adres przypisany do grupy interfejsów (one-to-many).
- **Anycast:** Adres przypisany do grupy interfejsów, ale pakiet jest dostarczany do najbliższego interfejsu (one-to-nearest).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Poprzednik: [[Adresacja IPv4]]
- Routing: [[Routing - Podstawy]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Brak adresu Broadcast w IPv6:** Zapamiętaj na 100%! W IPv6 całkowicie zrezygnowano z transmisji rozgłoszeniowej (Broadcast). Jej funkcje przejął **Multicast** oraz adresy link-local.
> 2. **Jednokrotne użycie `::`:** Bardzo popularne są pytania z błędnie skompresowanymi adresami IPv6, w których dwukropek `::` pojawia się dwukrotnie (np. `2001::abcd::1`). Taki adres jest **niepoprawny**, ponieważ nie da się jednoznacznie odtworzyć liczby brakujących zer!

## Przykładowe pytanie z bazy
**Pytanie:** Który typ komunikacji znany z IPv4 nie występuje w protokole IPv6?
a) Unicast
b) Broadcast
c) Multicast
d) Anycast

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** IPv6 eliminuje transmisje typu broadcast w celu oszczędzania pasma sieciowego i zasobów urządzeń. Ich rolę pełnią specjalne grupy multicastowe.
