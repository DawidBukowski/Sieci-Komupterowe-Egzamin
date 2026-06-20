---
tags: [stp, rstp, bpdu, pętla, warstwa_2, egzamin]
---

# Protokół STP

## Definicja / Zasada działania
**STP (Spanning Tree Protocol - IEEE 802.1D)** to protokół warstwy 2 służący do wykrywania i eliminowania pętli w przełączanej sieci LAN. Pętle fizyczne są konieczne dla redundancji, jednak bez STP powodują burze rozgłoszeniowe (broadcast storms), niestabilność tablic CAM oraz wielokrotne dostarczanie tych samych ramek.

STP logicznie blokuje redundantne porty, tworząc drzewo rozpinające bez pętli. Urządzenia wymieniają się ramkami konfiguracyjnymi **BPDU (Bridge Protocol Data Unit)** wysyłanymi co **2 sekundy**.

### Krok po kroku działania STP:
1. Wybór **Mostu Głównego (Root Bridge)** – zostaje nim przełącznik o **najniższym Bridge ID (BID)** (priorytet + adres MAC).
2. Wybór **Portów Głównych (Root Ports)** – jeden port na każdym przełączniku nie-Root o najmniejszym koszcie ścieżki do Root Bridge.
3. Wybór **Portów Wyznaczonych (Designated Ports)** – port o najniższym koszcie w każdym segmencie sieci.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Warstwa 2: [[Przełączanie w LAN]], [[VLAN]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Co blokuje STP:** STP zapobiega **pętlom w warstwie 2** (przełączanej). Nie ma nic wspólnego z zapobieganiem pętlom routingu w warstwie 3 (od tego są mechanizmy typu TTL czy Split Horizon).
> 2. **Wybór Root Bridge:** Zwróć uwagę na słowo **najniższy** priorytet/najniższy BID.
> 3. **Stany portów STP:** Blocking $\rightarrow$ Listening $\rightarrow$ Learning $\rightarrow$ Forwarding $\rightarrow$ Disabled.
>    - Port w stanie **Blocking** nie uczy się adresów MAC ani nie przesyła danych – odbiera jedynie BPDU.
>    - Port w stanie **Learning** (zapamiętywanie) uczy się adresów MAC (uzupełnia CAM), ale wciąż nie przesyła danych! Stan ten następuje bezpośrednio po stanie **Listening** (nasłuchiwanie).
> 4. **RSTP (IEEE 802.1w):** Wersja Rapid STP znacznie skraca czas zbieżności. Wprowadza pojęcie **łącza brzegowego (edge port)**, które jest podłączone bezpośrednio do hosta i przechodzi w stan Forwarding natychmiast, bez czekania.

## Przykładowe pytanie z bazy
**Pytanie:** Jaki stan protokołu STP następuje bezpośrednio po stanie nasłuchiwania (Listening)?
a) Przekazywanie (Forwarding)
b) Zapamiętywanie (Learning)
c) Wyłączanie (Disabled)
d) Blokowanie (Blocking)

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Po przejściu ze stanu Listening, port wchodzi w stan Learning (zapamiętywanie), w którym zaczyna budować tablicę CAM na podstawie odbieranych ramek, ale jeszcze nie przekazuje ruchu użytkownika.
