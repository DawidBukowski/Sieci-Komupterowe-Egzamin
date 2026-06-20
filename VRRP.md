---
tags: [vrrp, redundancja, brama, wirtualny_router, preemption, egzamin]
---

# VRRP

## Definicja / Zasada działania
**VRRP (Virtual Router Redundancy Protocol)** to otwarty protokół redundancji bramy domyślnej w sieci LAN. Grupuje kilka fizycznych routerów w jeden **router wirtualny** o wspólnym wirtualnym adresie IP oraz wirtualnym adresie MAC.
- Jeden router działa jako **Master** (aktywnie przesyła pakiety skierowane na IP wirtualne).
- Pozostałe routery są w stanie **Backup** i monitorują dostępność Mastera za pomocą komunikatów multicast.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Bramy: [[Routing - Podstawy]], [[Adresacja IPv4]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Wirtualny adres MAC:** VRRP korzysta z predefiniowanej puli adresów MAC: `00-00-5E-00-01-XX` (gdzie XX to szesnastkowy identyfikator grupy VRID).
> 2. **Wywłaszczanie (Preemption):** Domyślnie włączone. Oznacza to, że jeśli do sieci powróci router o wyższym priorytecie niż obecny Master, automatycznie **wywłaszczy go** i ponownie przejmie rolę Mastera.

## Przykładowe pytanie z bazy
**Pytanie:** W jakim celu wdraża się protokół VRRP w sieci lokalnej?
a) Aby automatycznie przydzielać adresy IP stacjom roboczym.
b) W celu zapobiegania pętlom w warstwie 2 przełączników.
c) Aby zapewnić wysoką dostępność (redundancję) bramy domyślnej.
d) Do dynamicznej wymiany tablic routingu między routerami.

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** VRRP pozwala dwóm lub więcej routerom dzielić wirtualny adres IP bramy domyślnej. W przypadku awarii podstawowego routera (Master), inny natychmiast przejmuje ruch bez konieczności zmiany konfiguracji u klientów.
