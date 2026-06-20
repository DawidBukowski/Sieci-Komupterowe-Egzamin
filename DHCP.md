---
tags: [dhcp, dora, broadcast, ip_helper, port_67, port_68, egzamin]
---

# DHCP

## Definicja / Zasada działania
**DHCP (Dynamic Host Configuration Protocol)** to protokół warstwy aplikacji działający w architekturze klient-serwer, służący do automatycznego przydzielania konfiguracji IP (adres IP, maska, brama, serwery DNS) urządzeniom w sieci. Działa w oparciu o UDP: port serwera **67**, port klienta **68**.

### Proces przydzielania adresu – DORA:
1. **Discover (Odkrycie):** Klient wysyła zapytanie rozgłoszeniowe (Broadcast) poszukujące serwera DHCP.
2. **Offer (Oferta):** Serwer DHCP rezerwuje adres IP i wysyła ofertę (najczęściej jako Unicast na MAC klienta, w zależności od systemu).
3. **Request (Żądanie):** Klient odpowiada rozgłoszeniowo (Broadcast), informując, że akceptuje ofertę od danego serwera.
4. **Acknowledgment (Potwierdzenie):** Serwer potwierdza dzierżawę adresu.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Adresy L3: [[Adresacja IPv4]]
- Transport: [[Protokół UDP]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Adres docelowy in Discover:** Wiadomość DHCP Discover wysyłana jest na docelowy adres IP **255.255.255.255** (rozgłoszenie sieciowe) oraz docelowy MAC **FF-FF-FF-FF-FF-FF**.
> 2. **DHCPDECLINE (Konflikt adresów):** Jeżeli po otrzymaniu potwierdzenia DHCPACK stacja sprawdzi (np. wysyłając zapytanie ARP), że przydzielony jej adres IP jest już fizycznie zajęty przez inne urządzenie w sieci lokalnej, wyśle do serwera komunikat **DHCPDECLINE** i odrzuci konfigurację.
> 3. **Zwolnienie adresu (DHCPRELEASE):** Klient może w dowolnym momencie zrezygnować z dzierżawy adresu IP, wysyłając do serwera wiadomość DHCPRELEASE.
> 4. **IP Helper-Address (Przekaźnik DHCP):** Zapytanie DHCP Discover (Broadcast) nie przejdzie przez router. Aby klienci z innych podsieci mogli pobrać IP z centralnego serwera, na interfejsie routera konfiguruje się funkcję **IP Helper** (ip helper-address), która zamienia broadcasty UDP na unicasty kierowane bezpośrednio do serwera DHCP. 
>    - *Haczyk:* Funkcja IP Helper **NIE** polega na przydzielaniu adresu IP lokalnie przez system operacyjny! To funkcja przekaźnika na routerze.

## Przykładowe pytanie z bazy
**Pytanie:** Jaki jest adres docelowy IP w wiadomości DHCPDISCOVER?
a) 0.0.0.0
b) 255.255.255.255
c) 192.168.1.254
d) 8.8.8.8

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Ponieważ stacja nie ma jeszcze adresu IP i nie zna adresu serwera DHCP, musi wysłać zapytanie na adres rozgłoszeniowy warstwy 3.
