---
tags: [topologia, gwiazda, mesh, magistrala, warstwa_1, egzamin]
---

# Topologie Sieciowe

## Definicja / Zasada działania
Topologia sieci określa strukturę połączeń między urządzeniami. Rozróżniamy topologię fizyczną (rzeczywiste okablowanie) oraz logiczną (sposób przepływu danych).
- **Magistrala (Bus):** Wszystkie stacje podłączone do jednego wspólnego kabla (medium współdzielone).
- **Gwiazda (Star):** Wszystkie urządzenia podłączone do jednego centralnego węzła (koncentratora lub przełącznika).
- **Siatka (Mesh):** Urządzenia połączone bezpośrednio ze sobą (pełna siatka - każdy z każdym; częściowa - wybrane połączenia). Zapewnia najwyższą niezawodność.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Dostęp do medium: [[CSMA-CD]]
- Urządzenia centralne: [[Przełączanie w LAN]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Początki Ethernetu:** Fizyczna topologia pierwszych sieci Ethernet to **magistrala (bus)** oparta na kablu koncentrycznym. Pamiętaj o tym, bo współczesny Ethernet kojarzy się z gwiazdą.
> 2. **Ilość połączeń w topologii Mesh:** Dla pełnej siatki (full mesh) z $N$ węzłami potrzeba dokładnie $\frac{N(N-1)}{2}$ fizycznych dwukierunkowych łączy. Baza pytań zawiera podchwytliwe pytania o sieci z 25 komputerami – topologia gwiazdy wymaga wtedy tylko 25 kabli, podczas gdy mesh aż 300!
> 3. **Topologia "Stub":** Zapamiętaj, że w nomenklaturze LAN **nie istnieje** topologia fizyczna o nazwie "stub" (jest to pojęcie logiczne np. w OSPF).
> 4. **Podwójny pierścień:** Obecny standard Ethernet **nie korzysta** z topologii podwójnego pierścienia (była ona domeną standardu FDDI).

## Przykładowe pytanie z bazy
**Pytanie:** W sieci składającej się z 25 komputerów, która topologia fizyczna wymaga największej liczby połączeń kablowych?
a) gwiazda
b) siatka (mesh)
c) magistrala
d) pierścień

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Pełna siatka dla 25 komputerów wymaga $\frac{25 \times 24}{2} = 300$ kabli. Gwiazda wymaga tylko 25 kabli (po jednym do przełącznika), pierścień 25 kabli, a magistrala jednego głównego kabla (magistrali).
