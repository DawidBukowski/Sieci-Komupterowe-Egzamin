---
tags: [model_odniesienia, iso_osi, tcp_ip, enkapsulacja, pdu, egzamin]
---

# Model ISO-OSI vs TCP-IP

## Definicja / Zasada działania
Komunikacja sieciowa opiera się na warstwowych modelach odniesienia. **Model ISO/OSI** (7 warstw) jest modelem koncepcyjnym, natomiast **Model TCP/IP** (4 lub 5 warstw) jest rzeczywistym standardem implementacyjnym Internetu. 

Enkapsulacja to proces pakowania danych w nagłówki wyższych warstw podczas schodzenia w dół stosu protokołów. Każda warstwa posiada własną jednostkę danych – **PDU (Protocol Data Unit)**.

### Porównanie Warstw i ich PDU:
1. **Warstwa Aplikacji / Prezentacji / Sesji** (ISO-OSI) $\rightarrow$ Warstwa Aplikacji (TCP/IP) $\rightarrow$ PDU: **Dane**
2. **Warstwa Transportowa** $\rightarrow$ Warstwa Transportowa $\rightarrow$ PDU: **Segment** (TCP) / **Datagram** (UDP)
3. **Warstwa Sieciowa** $\rightarrow$ Warstwa Internetu $\rightarrow$ PDU: **Pakiet** (lub Datagram IP)
4. **Warstwa Łącza Danych** $\rightarrow$ Warstwa Dostępu do Sieci $\rightarrow$ PDU: **Ramka**
5. **Warstwa Fizyczna** $\rightarrow$ Warstwa Dostępu do Sieci $\rightarrow$ PDU: **Bit**

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Adresacja logiczna: [[Adresacja IPv4]], [[Adresacja IPv6]]
- Transport: [[Protokół TCP]], [[Protokół UDP]]
- Warstwa 2: [[Przełączanie w LAN]], [[Podwarstwy MAC i LLC]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Kolejność PDU przy hermetyzacji:** Zapamiętaj dokładną kolejność schodzenia w dół: **dane $\rightarrow$ segment $\rightarrow$ pakiet $\rightarrow$ ramka $\rightarrow$ bit**. Pytania z bazy często mieszają te pojęcia (np. podmieniając segment z pakietem).
> 2. **Zadania Warstwy Łącza Danych:** Warstwa ta odpowiada za kontrolę błędów, podział na ramki oraz kontrolę przepływu. **NIE** odpowiada za *kodowanie kanałowe* (które jest zadaniem warstwy fizycznej!).
> 3. **Przynależność ICMP:** Protokół ICMP jest protokołem warstwy **sieciowej/Internetu**, a nie warstwy sesji lub transportowej!
> 4. **Urządzenia 7-warstwowe:** Pytania z bazy pytają, które urządzenia działają we wszystkich 7 warstwach. Poprawna odpowiedź to **serwer WWW** oraz **host sieciowy** (komputer). Standardowy przełącznik działa w warstwie 2, a router w warstwie 3.

## Przykładowe pytanie z bazy
**Pytanie:** Podaj odpowiednią kolejność PDU przy hermetyzacji danych:
a) dane, ramka, segment, pakiet, bit
b) dane, pakiet, segment, ramka, bit
c) dane, segment, pakiet, ramka, bit
d) dane, segment, ramka, pakiet, bit

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** Dane z warstwy aplikacji są dzielone na segmenty (L4), następnie pakowane w pakiety IP (L3), enkapsulowane w ramki Ethernet (L2) i ostatecznie przesyłane jako bity (L1) w medium fizycznym.
