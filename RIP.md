---
tags: [rip, wektor_odległości, metryka, split_horizon, route_poisoning, egzamin]
---

# RIP

## Definicja / Zasada działania
**RIP (Routing Information Protocol)** to klasyczny protokół routingu dynamicznego typu **wektora odległości** (Distance Vector).
- **Metryka:** Liczba przeskoków (**hop count**). Każdy router po drodze to 1 hop.
- **Maksymalna metryka:** Limit wynosi **15** przeskoków. Odległość **16** oznacza sieć nieosiągalną (nieskończoność).
- **Aktualizacje:** RIP wysyła **całą swoją tablicę routingu** do bezpośrednich sąsiadów okresowo co **30 sekund** za pomocą protokołu UDP na port **520**.
- **Wersje:** RIPv1 to protokół klasowy. RIPv2 to protokół bezklasowy (obsługuje maski VLSM i CIDR oraz multicast `224.0.0.9` zamiast broadcastu).

### Mechanizmy zapobiegania pętlom routingu:
1. **Split Horizon:** Router nie wysyła informacji o trasie z powrotem przez ten sam interfejs, z którego ją otrzymał.
2. **Route Poisoning / Poison Reverse:** Gdy sieć ulega awarii, router natychmiast rozgłasza tę trasę z metryką 16 (nieskończoność), "zatruwając" ją, aby zmusić inne routery do jej usunięcia.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Podstawy: [[Routing - Podstawy]]
- Konkurencja: [[OSPF]], [[EIGRP]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Co wysyła RIP:** Protokoły wektora odległości (takie jak RIP) wysyłają **całą tablicę routingu** do sąsiadów. OSPF wysyła tylko informacje o stanie swoich łączy (LSA).
> 2. **Metryka RIP:** RIP patrzy wyłącznie na liczbę routerów po drodze (hops). Zupełnie ignoruje przepustowość (pasmo) łącza. Ścieżka przez 1 router łączem 64 kb/s będzie dla RIP lepsza niż przez 2 routery łączem światłowodowym 10 Gb/s!
> 3. **Limit 15 skoków:** Z tego powodu RIP nadaje się tylko do małych sieci. Każda sieć oddalona o 16 lub więcej przeskoków jest uznawana za nieosiągalną.
> 4. **Równoważenie obciążenia (Load Balancing):** RIP ma możliwość równoważenia obciążenia na wielu ścieżkach o **równej** metryce.

## Przykładowe pytanie z bazy
**Pytanie:** Jaką metrykę stosuje protokół RIP do wyznaczania najlepszej ścieżki?
a) Pasmo (bandwidth)
b) Koszt (cost)
c) Liczba przeskoków (hop count)
d) Opóźnienie (delay)

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** RIP mierzy odległość do sieci docelowej wyłącznie w liczbie routerów pośredniczących, które pakiet musi pokonać (maksymalnie 15).
