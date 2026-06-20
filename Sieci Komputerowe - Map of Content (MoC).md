---
tags: [spis_treści, moc, indeks, egzamin]
---

# Sieci Komputerowe - Map of Content (MoC)

Notatka główna agregująca całą wiedzę wymaganą do zdania egzaminu z Sieci Komputerowych na 100%.

## 🗺️ Graf Powiązań Tematycznych

### [[Kategoria 1: Fundamenty i Warstwa Fizyczna / Łącza Danych]]
* [[Model ISO-OSI vs TCP-IP]] – Szkielet koncepcyjny i struktura jednostek danych PDU.
* [[Topologie Sieciowe]] – Fizyczna i logiczna architektura połączeń w sieciach LAN.
* [[CSMA-CD]] – Dostęp do współdzielonego medium transmisyjnego i detekcja kolizji.
* [[Podwarstwy MAC i LLC]] – Podział warstwy 2 na część sprzętową i niezależną od medium część logiczną.
* [[Przełączanie w LAN]] – Działanie przełączników L2, tablica CAM oraz mechanizmy przełączania ramek i autonegocjacji.
* [[VLAN]] – Wirtualna segmentacja sieci LAN i separacja domen rozgłoszeniowych.
* [[Protokół STP]] – Zapobieganie pętlom i burzom rozgłoszeniowym w warstwie 2.

### [[Kategoria 2: Warstwa Sieciowa (Routing i Adresacja)]]
* [[Adresacja IPv4]] – Matematyka podsieci, klasy adresów oraz planowanie adresacji z użyciem VLSM i CIDR.
* [[Adresacja IPv6]] – Nowoczesna adresacja 128-bitowa, eliminacja broadcastu i kompresja zapisu.
* [[Protokół ARP]] – Łącznik pomiędzy IP (L3) a MAC (L2) w sieci lokalnej, rola Proxy ARP.
* [[ICMP]] – Diagnostyka sieciowa i raportowanie błędów (narzędzia ping/traceroute).
* [[Routing - Podstawy]] – Decyzje routera, LPM (Longest Prefix Match) oraz Dystans Administracyjny.
* [[RIP]] – Protokół routingu wektora odległości oparty na liczbie przeskoków.
* [[OSPF]] – Zaawansowany protokół stanu łącza oparty na algorytmie SPF (Dijkstra) i podziale na obszary.
* [[EIGRP]] – Szybki, hybrydowy protokół routingu bazujący na algorytmie DUAL.

### [[Kategoria 3: Usługi, Transport i Aplikacje]]
* [[DHCP]] – Dynamiczne przydzielanie adresacji (proces DORA) i rola IP Helpera na routerze.
* [[NAT i PAT]] – Translacja adresów prywatnych na publiczne, oszczędzanie IPv4 i rola ALG.
* [[VRRP]] – Protokół wysokiej dostępności bramy domyślnej w sieci lokalnej.
* [[Protokół TCP]] – Połączeniowy transport danych, kontrola przepływu (sliding window) i przeciążeń (slow start).
* [[Protokół UDP]] – Szybki, bezpołączeniowy transport z minimalnym nagłówkiem (8 bajtów).
* [[Dostarczanie Międzyprocesowe i DNS]] – Identyfikacja połączeń (gniazda), rola portów i system DNS.
* [[Listy ACL i Maski Odwrócone]] – Bezpieczeństwo na routerze, filtrowanie pakietów i składnia Wildcard.

---
📅 *Notatki przygotowane pod kątem bazy pytań egzaminacyjnych z uwzględnieniem pułapek akademickich.*
