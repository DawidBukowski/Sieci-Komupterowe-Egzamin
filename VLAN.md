---
tags: [vlan, 802_1q, trunk, access, tagowanie, egzamin]
---

# VLAN

## Definicja / Zasada działania
**VLAN (Virtual Local Area Network)** to logiczny podział fizycznej sieci przełączników na mniejsze, niezależne **domeny rozgłoszeniowe** (broadcast domains). 
- **Port Access:** Służy do podpięcia pojedynczych stacji roboczych. Ramki opuszczające ten port i wchodzące na komputer są **nietagowane**.
- **Port Trunk:** Łącze łączące przełączniki lub przełącznik z routerem. Umożliwia przesyłanie ruchu z wielu sieci VLAN za pomocą tagowania ramek (standard **IEEE 802.1Q**). 
- Tag 802.1Q składa się z: TPID (0x8100), Priorytetu PCP (3 bity), CFI (1 bit) oraz VLAN ID (12 bitów).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- L2: [[Przełączanie w LAN]], [[Protokół STP]]
- L3: [[Routing - Podstawy]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Minimalny rozmiar ramki z tagiem VLAN:** Standardowa ramka Ethernet ma min. 64 bajty. Tag 802.1Q dodaje 4 bajty metadanych. Z tego powodu minimalna ramka na porcie trunk ma **68 bajtów**. 
> 2. **Ruch między VLANami:** Ruch między różnymi sieciami VLAN **nie może** odbywać się w warstwie 2. Wymaga to użycia routera lub przełącznika warstwy 3 (routing wewnątrz-VLAN / router-on-a-stick). Sam port przełącznika nie potrafi przekazać ruchu między VLAN-ami.
> 3. **VLAN Natywny (Native VLAN):** Do jakiego VLANu przypisywana jest nietagowana ramka wchodząca na port trunk? Trafia ona do **VLANu natywnego** (domyślnie VLAN 1).
> 4. **Domyślny port trunk:** Jeśli na porcie trunk nie skonfigurujemy dozwolonych VLAN-ów, to domyślnie akceptuje on ruch ze **wszystkich** VLAN-ów.

## Przykładowe pytanie z bazy
**Pytanie:** Jaki jest minimalny rozmiar ramki Ethernet ze znacznikiem VLAN (802.1Q)?
a) 64 B
b) 68 B
c) 1518 B
d) 518 B

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Standardowa minimalna ramka (64 bajty) zostaje rozszerzona o 4-bajtowy tag 802.1Q (2B EtherType 0x8100 + 2B TCI), dając 68 bajtów.
