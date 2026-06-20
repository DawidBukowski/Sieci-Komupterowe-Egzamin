---
tags: [warstwa_2, switch, cam, autonegocjacja, store_and_forward, cut_through, egzamin]
---

# Przełączanie w LAN

## Definicja / Zasada działania
Przełącznik (Switch) to urządzenie warstwy 2, które filtruje i przekazuje ramki na podstawie fizycznych adresów MAC. 
Przełącznik buduje tablicę mapowania portów na adresy MAC (tzw. **tablicę CAM**) poprzez analizę **źródłowych adresów MAC** w przychodzących ramkach. Przekazywanie (przełączanie) ramek odbywa się na podstawie **docelowych adresów MAC**.

### Tryby przełączania:
1. **Store-and-forward:** Przełącznik odbiera całą ramkę, weryfikuje sumę kontrolną FCS i dopiero wtedy przesyła dalej (najbezpieczniejszy, ale najwolniejszy).
2. **Cut-through (Fast-forward):** Przełącznik przesyła ramkę natychmiast po odczytaniu docelowego adresu MAC (najszybszy, ale może przesyłać uszkodzone ramki).
3. **Fragment-free:** Przełącznik odczytuje pierwsze 64 bajty ramki (aby wykluczyć ramki uszkodzone przez kolizję) i zaczyna przesyłanie.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Podstawy: [[Model ISO-OSI vs TCP-IP]], [[Topologie Sieciowe]]
- Pętle: [[Protokół STP]], [[VLAN]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **How CAM Table learns:** Przełącznik uczy się adresów i buduje tablicę CAM **WYŁĄCZNIE na podstawie ŹRÓDŁOWEGO adresu MAC**. Z kolei decyzję o przełączeniu podejmuje na podstawie **DOCELOWEGO adresu MAC**. To kluczowe rozróżnienie!
> 2. **Autonegocjacja w Ethernet:** Proces ten dobiera parametry tak, aby dopasować prędkość i duplex do **wolniejszego/najsłabszego** urządzenia na łączu. Nie służy do przyspieszania wolnych urządzeń! Musi być włączona po obu stronach łącza (konfigurowanie tylko po jednej stronie prowadzi do awarii - duplex mismatch).
> 3. **Domeny kolizyjne na Switchu:** Każdy port przełącznika stanowi **osobną dwupunktową domenę kolizyjną**. Przełącznik eliminuje kolizje w LAN.
> 4. **Pasmo na port:** Jeśli 10 komputerów jest podłączonych do 24-portowego przełącznika Fast Ethernet (100 Mbps), to dla każdego komputera dostępne jest dedykowane pasmo **100 Mbps** (w hubie pasmo byłoby dzielone: 100/10 = 10 Mbps).
> 5. **Błąd w bazie pytań (Rozmiar ramki):** W bazie pytań na pytanie o największą ramkę Ethernet poprawna odpowiedź to **1518 bitów** – uwaga, to ewidentny błąd twórcy testu (powinno być 1518 bajtów), ale musisz zaznaczyć tę opcję, aby mieć punkt!

## Przykładowe pytanie z bazy
**Pytanie:** Przełącznik buduje tablicę przełączania (CAM) na podstawie:
a) Docelowego adresu MAC
b) Źródłowego adresu MAC
c) Źródłowego adresu IP
d) Docelowego adresu IP

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Analizując nagłówek nadesłanej ramki, przełącznik sprawdza skąd ona nadeszła (źródłowy MAC) i przypisuje ten adres do portu fizycznego, na którym ramka się pojawiła.
