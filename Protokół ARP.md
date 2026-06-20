---
tags: [arp, proxy_arp, rarp, mac, ip, egzamin]
---

# Protokół ARP

## Definicja / Zasada działania
**ARP (Address Resolution Protocol)** to protokół służący do mapowania logicznych adresów IP (warstwa 3) na fizyczne adresy MAC (warstwa 2) w sieci lokalnej.

### Działanie ARP:
1. Host chce wysłać pakiet do IP docelowego w tej samej sieci, ale nie zna jego adresu MAC.
2. Host wysyła **ARP Request** jako ramkę **rozgłoszeniową** (Broadcast) na adres MAC: `FF-FF-FF-FF-FF-FF`.
3. Wszystkie stacje odbierają zapytanie, ale odpowiada tylko ta, która ma szukany adres IP.
4. Odpowiedź **ARP Reply** jest wysyłana jako **jednoodbiorcza** (Unicast) bezpośrednio do pytającego.
5. Host zapisuje parę IP-MAC w swojej tablicy ARP (ARP Cache) na określony czas.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Powiązane adresy: [[Adresacja IPv4]], [[Przełączanie w LAN]]
- Diagnostyka: [[ICMP]]

> [!WARNING] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Adresy docelowe w zapytaniu:** Zapytanie ARP Request wysyłane jest na docelowy adres IP stacji szukanej, ale docelowy adres MAC ramki to zawsze **FF-FF-FF-FF-FF-FF** (Broadcast). Odpowiedź ARP Reply leci już jako Unicast na konkretny MAC stacji pytającej.
> 2. **Przechodzenie przez Routery:** Pakiety ARP są ramkami warstwy 2 i **nie są przekazywane przez routery** do innych sieci! ARP działa wyłącznie w obrębie jednej domeny rozgłoszeniowej.
> 3. **Proxy ARP (Haczyk z udawaniem MAC):** Jeśli host próbuje skontaktować się z urządzeniem w innej podsieci, ale ma błędnie ustawioną maskę (myśli, że cel jest w jego sieci lokalnej), wyśle zapytanie ARP. Router z włączonym **Proxy ARP** odpowie na to zapytanie, przesyłając **własny adres MAC**, umożliwiając komunikację. Jeśli Proxy ARP zostanie wyłączone na interfejsie routera, komunikacja przy złej masce na hoście nie zadziała!
> 4. **RARP (Reverse ARP):** RARP działa odwrotnie do ARP – służy do uzyskania adresu IP na podstawie znanego adresu MAC (wykorzystywane historycznie przez stacje bezdyskowe).

## Przykładowe pytanie z bazy
**Pytanie:** Jaki jest adres docelowy MAC w ramce zapytania ARP (ARP Request)?
a) Adres MAC bramy domyślnej
b) 00-00-00-00-00-00
c) FF-FF-FF-FF-FF-FF
d) Adres MAC stacji docelowej

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** Ponieważ stacja pytająca nie zna adresu MAC celu, musi wysłać zapytanie do wszystkich hostów w sieci lokalnej (rozgłoszenie warstwy 2).
