---
tags: [ipv4, podsieci, maska, vlsm, cidr, klasy_adresów, egzamin]
---

# Adresacja IPv4

## Definicja / Zasada działania
Adres IPv4 to logiczny identyfikator warstwy sieciowej składający się z **32 bitów** zapisywanych w formacie czterech oktetów rozdzielonych kropkami (np. `192.168.1.1`). Składa się z części sieciowej oraz części hosta, a granicę między nimi wyznacza **maska podsieci**.

### Klasy adresów (Classful):
- **Klasa A:** Pierwszy bit: `0` (zakres 1-126), domyślna maska `/8` (`255.0.0.0`)
- **Klasa B:** Pierwsze bity: `10` (zakres 128-191), domyślna maska `/16` (`255.255.0.0`)
- **Klasa C:** Pierwsze bity: `110` (zakres 192-223), domyślna maska `/24` (`255.255.255.0`)
- **Klasa D:** Pierwsze bity: `1110` (zakres 224-239) – Multicast (ruch grupowy)
- **Klasa E:** Pierwsze bity: `1111` (zakres 240-255) – Eksperymentalna

### Obliczanie podsieci:
- Liczba dostępnych adresów hostów w podsieci o masce z $h$ bitami hosta wynosi: **$2^h - 2$** (odejmujemy adres sieci i adres rozgłoszeniowy).
- **VLSM (Variable Length Subnet Mask):** Umożliwia podział tej samej puli adresowej za pomocą masek o różnej długości.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Następca: [[Adresacja IPv6]]
- Routing: [[Routing - Podstawy]], [[RIP]], [[OSPF]]
- ACL: [[Listy ACL i Maski Odwrócone]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Dlaczego tracimy 2 adresy:** W każdej podsieci tracimy dokładnie 2 adresy (pierwszy - adres sieci, ostatni - adres rozgłoszeniowy). Adresy te **nie mogą** być przypisane do urządzeń. Na przykład adres `192.168.10.0` przy masce `/24` to adres sieci i nie można go przypisać do serwera!
> 2. **Hosty w podsieci /30:** Maska `/30` (np. w sieci punkt-punkt) daje tylko $2^2 - 2 = 2$ użyteczne adresy dla hostów. Jeśli sieć to `192.168.32.24/30`, to adresami hostów mogą być tylko `.25` i `.26`. Adres `.27` to broadcast.
> 3. **Obliczanie maski dla danej liczby hostów:** 
>    - Dla 112 hostów potrzebujesz maski `/25` (daje $2^7-2 = 126$ hostów. Maska `/26` daje tylko $62$ hosty – za mało!).
>    - Dla 1002 hostów potrzebujesz maski `/22` ($2^{10}-2 = 1022$ hostów).
> 4. **Adres pętli zwrotnej (Loopback):** Cała klasa `127.0.0.0/8` jest zarezerwowana na pętlę zwrotną. Oznacza to, że np. `127.0.0.2` jest poprawnym adresem pętli lokalnej (nie tylko `127.0.0.1`!).
> 5. **Brama domyślna w tej samej podsieci:** Jeśli host ma adres IP `10.254.254.1/24`, jego brama domyślna musi być w tej samej podsieci (np. `10.254.254.254`). Jeśli w teście pojawi się brama `10.254.254.255`, połączenie z Internetem nie zadziała, ponieważ `.255` w masce `/24` to adres rozgłoszeniowy!
> 6. **Adresy prywatne vs publiczne:** Pamiętaj, które adresy są prywatne (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12` (do `172.31.255.255`), `192.168.0.0/16`. Adresy takie jak `172.32.0.0` czy `192.16.10.10` są **publiczne**!
> 7. **Podział Klasy B o masce /24:** Jeśli operator przydzielił pulę klasy B (np. `189.10.0.0`) i podzielił ją maską `/24`, to mamy $2^8 = 256$ podsieci (w bazie pytań błędnie pojawia się czasem opcja "216 podsieci" jako poprawna ze względu na literówkę autora - miej to na uwadze). W każdej podsieci istnieją dokładnie 254 użyteczne adresy hostów.

## Przykładowe pytanie z bazy
**Pytanie:** Jaki jest adres podsieci dla stacji o adresie IP 70.5.1.68/28?
a) 70.5.1.1
b) 70.5.1.31
c) 70.5.1.0
d) 70.5.1.64

**Poprawna odpowiedź:** **d)**
**Uzasadnienie:** Maska `/28` to binarnie 28 jedynek i 4 zera na końcu (skok sieci co 16 adresów: 0, 16, 32, 48, 64, 80...). Adres 68 wpada w przedział 64-79. Adresem sieci jest 70.5.1.64, a adresem rozgłoszeniowym 70.5.1.79.
