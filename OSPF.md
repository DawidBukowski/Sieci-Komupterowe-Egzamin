---
tags: [ospf, stan_łącza, spf, dijkstra, lsa, dr_bdr, obszary, egzamin]
---

# OSPF

## Definicja / Zasada działania
**OSPF (Open Shortest Path First)** to zaawansowany protokół routingu dynamicznego typu **stanu łącza** (Link State). 
Zamiast wymieniać się tablicami routingu, routery OSPF przesyłają informacje o stanie swoich bezpośrednich połączeń – **LSA (Link State Advertisement)**. Wszystkie routery w danym obszarze budują identyczną bazę danych stanu łączy – **LSDB (Link State Database)**. 

Następnie każdy router uruchamia **algorytm SPF (Dijkstra)**, budując drzewo najkrótszych ścieżek bez pętli z własnej perspektywy i na jego podstawie uzupełnia tablicę routingu.

### Podział na obszary (Areas):
OSPF dzieli sieć na obszary w celu zmniejszenia obciążenia CPU/RAM routerów. Obszar **Area 0** to obszar szkieletowy (backbone area) i wszystkie inne obszary muszą być fizycznie lub logicznie do niego podłączone.
- **ABR (Area Border Router):** Router łączący różne obszary OSPF (np. Area 0 i Area 1).
- **ASBR (Autonomous System Boundary Router):** Router łączący sieć OSPF z zewnętrznym światem (innym protokołem routingu lub trasami statycznymi).
- **Router wewnętrzny:** Router, którego wszystkie interfejsy należą do jednego obszaru.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Podstawy: [[Routing - Podstawy]]
- Alternatywy: [[RIP]], [[EIGRP]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Czym jest SPF (Dijkstra) – KRYTYCZNY HACZYK:** W bazie pytań Kahoot zdanie **"SPF to algorytm routingu" jest oznaczone jako FAŁSZYWE/NIEPRAWDZIWE**. Dlaczego? Ponieważ SPF (Shortest Path First) to matematyczny algorytm grafowy służący do wyznaczania najkrótszej ścieżki w grafie, natomiast protokołem routingu jest **OSPF**. Nie pomyl tych pojęć!
> 2. **Metryka OSPF:** OSPF wylicza koszt (cost) ścieżki na podstawie **przepustowości (pasma)** łącza wg wzoru: $Cost = \frac{Bandwidth\_Reference}{Interface\_Bandwidth}$.
> 3. **Wybór DR i BDR:** W sieciach rozgłoszeniowych (np. Ethernet) routery wybierają **DR (Designated Router)** oraz **BDR (Backup DR)** w celu optymalizacji wymiany LSA (routery wymieniają bazy tylko z DR/BDR, a nie każdy z każdym). Domyślnie identyfikatorem routera (Router ID) zostaje **najwyższy adres IP na aktywnym interfejsie fizycznym** (lub najwyższy adres loopback, jeśli jest skonfigurowany).
> 4. **Zbieżność w OSPF:** Po osiągnięciu zbieżności (convergence) na każdym routerze OSPF w tym samym obszarze **identyczna musi być baza danych stanu łączy (Link State Database - LSDB)**. Konfiguracja ani tablice routingu nie muszą być identyczne!
> 5. **Hermetyzacja OSPF:** Wiadomości OSPF są enkapsulowane bezpośrednio w pakietach IP (IP Protocol 89), nie używają TCP ani UDP!
> 6. **Wpływ awarii:** Podział sieci na obszary OSPF chroni przed niestabilnością – awaria/flapping łączy w jednym obszarze nie powoduje ponownego przeliczania algorytmu SPF w innych obszarach (niestabilność nie przenosi się dalej niż obszar).

## Przykładowe pytanie z bazy
**Pytanie:** Po osiągnięciu zbieżności, co będzie identyczne na każdym routerze OSPF w tym samym obszarze?
a) Konfiguracja routera
b) Tablica routingu
c) Baza danych stanu łączy (Link State Database)
d) Pakiety Link State Hello

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** Istotą protokołów Link-State jest posiadanie przez wszystkie routery w obszarze dokładnie tej samej mapy topologii sieci (LSDB), na bazie której każdy z osobna liczy własne trasy algorytmem SPF.
