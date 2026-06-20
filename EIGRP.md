---
tags: [eigrp, hybrydowy, dual, metryka, cisco, egzamin]
---

# EIGRP

## Definicja / Zasada działania
**EIGRP (Enhanced Interior Gateway Routing Protocol)** to zaawansowany protokół routingu dynamicznego określany jako protokół **hybrydowy** (łączy zalety protokołów wektora odległości i stanu łącza). 
Wykorzystuje autorski algorytm **DUAL (Diffusing Update Algorithm)** w celu zapewnienia błyskawicznej zbieżności i zapobiegania pętlom routingu. EIGRP przechowuje alternatywne trasy wolne od pętli (Feasible Successors), co umożliwia natychmiastowe przełączenie w przypadku awarii trasy głównej (Successor).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Podstawy: [[Routing - Podstawy]]
- Inne protokoły: [[RIP]], [[OSPF]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Złożona metryka EIGRP:** EIGRP nie korzysta z prostej metryki (jak RIP - hop count, czy OSPF - pasmo). Domyślna metryka EIGRP jest wyliczana na podstawie **przepustowości (bandwidth)** oraz **opóźnienia (delay)** łącza. Niezawodność (reliability) i obciążenie (load) są parametrami opcjonalnymi (domyślnie wyłączonymi).
> 2. **Własność protokołu:** EIGRP przez wiele lat był protokołem **własnościowym firmy Cisco** (Cisco proprietary). Choć obecnie jest otwartym standardem, baza pytań wciąż klasyfikuje go jako protokół własnościowy.

## Przykładowe pytanie z bazy
**Pytanie:** EIGRP to protokół:
a) stanu łącza open source
b) wektora odległości oparty na hop count
c) własnościowy/hybrydowy
d) działający w warstwie aplikacji

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** EIGRP został stworzony przez firmę Cisco jako ulepszenie protokołu IGRP i łączy w sobie cechy protokołów stanu łącza (wysyłanie aktualizacji tylko przy zmianach) oraz wektora odległości.
