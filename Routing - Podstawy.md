---
tags: [routing, tablica_routingu, lpm, brama_domyślna, dystans_administracyjny, egzamin]
---

# Routing - Podstawy

## Definicja / Zasada działania
Routing to proces wyznaczania trasy i przesyłania pakietów IP między różnymi sieciami przez routery. Decyzje o przekazywaniu pakietów podejmowane są na podstawie **tablicy routingu**.

### Kluczowe zasady podejmowania decyzji:
1. **LPM (Longest Prefix Match - Najdłuższe dopasowanie):** Router porównuje adres docelowy pakietu z wpisami w tablicy. Jeśli pasuje kilka tras, wybiera tę z **najdłuższą maską podsieci** (najbardziej szczegółową).
2. **Metryka:** Jeśli router ma kilka tras do tej samej sieci o tej samej długości maski, wybiera tę z **najniższą metryką** (kosztem).
3. **Dystans Administracyjny (AD):** Określa wiarygodność źródła trasy (np. trasa bezpośrednio podłączona ma AD=0, statyczna AD=1, OSPF AD=110, RIP AD=120). Wybierana jest trasa o **najniższym AD**.
4. **Trasa domyślna (Default Route):** Trasa oznaczona jako `0.0.0.0/0` (lub z maską 0). Jest używana, gdy w tablicy routingu nie ma żadnego innego dopasowania do adresu docelowego.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Adresacja: [[Adresacja IPv4]], [[Adresacja IPv6]]
- Protokoły: [[RIP]], [[OSPF]], [[EIGRP]], [[VRRP]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Co decyduje w pierwszej kolejności:** Najważniejsza w routingu jest zasada **najdłuższego dopasowania (LPM)**. Dopiero gdy długość maski pasujących wpisów jest identyczna, router patrzy na Dystans Administracyjny (AD) oraz Metrykę!
> 2. **Brak trasy i brak trasy domyślnej:** Jeśli w tablicy routingu nie ma pasującego wpisu i nie skonfigurowano trasy domyślnej (`0.0.0.0/0`), pakiet jest natychmiast **odrzucany**, a router odsyła ICMP Destination Unreachable.
> 3. **Oznaczenia tras w Cisco:** Trasa bezpośrednio przyłączona do interfejsu oznaczona jest literą **C** (Connected), a sam adres interfejsu literą **L** (Local). AD takiej trasy wynosi 0.
> 4. **Adresy IP na interfejsach routera:** Interfejsy routera uczestniczące w routingu **muszą** należeć do różnych sieci logicznych (różnych prefiksów sieciowych). Nie można przypisać adresów z tej samej sieci na dwóch interfejsach tego samego routera.

## Przykładowe pytanie z bazy
**Pytanie:** Zasada najdłuższego dopasowania w tablicy routingu oznacza, że:
a) Do przesłania pakietu wybierana jest ścieżka o największym paśmie.
b) Do przesłania pakietu wybierana jest ścieżka o najmniejszej liczbie przeskoków.
c) Do przesłania pakietu wybierana jest ścieżka o prefiksie docelowym i najdłuższej możliwej masce.
d) Do przesłania pakietu wybierana jest ścieżka dopasowana jako pierwsza w tablicy.

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** Router zawsze preferuje najbardziej specyficzną (najwęższą) trasę do celu, czyli tę z najdłuższym pasującym prefiksem (najdłuższą maską).
