---
tags: [nat, pat, napt, adresy_prywatne, alg, stun, egzamin]
---

# NAT i PAT

## Definicja / Zasada działania
**NAT (Network Address Translation)** to technika mapowania adresów IP z jednej przestrzeni adresowej na inną. Głównym zastosowaniem jest oszczędzanie publicznej przestrzeni IPv4 poprzez mapowanie wielu adresów prywatnych (używanych w sieci lokalnej) na jeden lub więcej publicznych adresów IP używanych w Internecie.

### Rodzaje translacji:
- **Statyczny NAT:** Mapowanie 1:1 jednego adresu prywatnego na jeden publiczny (używane np. do publikacji serwerów w LAN).
- **Dynamiczny NAT:** Mapowanie wielu do wielu z puli wolnych adresów publicznych.
- **PAT (Port Address Translation) / NAPT:** Mapowanie wielu adresów prywatnych na jeden publiczny adres IP przy użyciu **różnych numerów portów źródłowych**. Umożliwia tysiącom hostów jednoczesne korzystanie z jednego publicznego adresu IP.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Adresy: [[Adresacja IPv4]]
- Protokół transportu: [[Protokół TCP]], [[Protokół UDP]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Co modyfikuje NAT:** NAT zamienia wartości w nagłówku IP/portów. PAT modyfikuje tzw. **czwórkę identyfikatorów** gniazda (źródłowy IP, docelowy IP, źródłowy port, docelowy port).
> 2. **ALG (Application Layer Gateway):** Jeśli protokół aplikacji (np. FTP w trybie aktywnym, SIP) przesyła adresy IP wewnątrz swoich danych aplikacyjnych (payloadu), standardowy NAT zepsuje działanie usługi. Usługa zadziała tylko wtedy, gdy router ma uruchomiony mechanizm **ALG**, który potrafi zajrzeć do danych aplikacji i zmodyfikować tam adres IP.
> 3. **STUN a Symmetric NAT:** Protokoły P2P (np. VoIP, gry) używają serwera STUN to wykrywania typu NAT. Serwer STUN **nie poradzi sobie z Symmetric NAT** (w którym mapowanie zależy od portu docelowego). Z poradzeniem sobie z Symmetric NAT radzi sobie dopiero serwer TURN.
> 4. **Przekierowanie portów (Port Forwarding):** Port forwarding to tzw. Destination NAT (DNAT). Pamiętaj, że przekierowanie portów **nie może** być typem źródłowego NAT (Source NAT)!
> 5. **IPSec NAT Traversal:** Szyfrowany ruch IPSec blokuje działanie PAT, ponieważ nie posiada portów TCP/UDP (używa protokołu ESP). Rozwiązaniem jest mechanizm NAT Traversal (NAT-T), który enkapsuluje ruch IPSec w port UDP **4500**.
> 6. **Nazewnictwo adresów (Cisco):** 
>    - *Inside Local:* Adres IP hosta w sieci prywatnej (np. `192.168.1.10`).
>    - *Inside Global:* Publiczny adres IP nadany przez router dla hosta wewnętrznego (widziany z Internetu).

## Przykładowe pytanie z bazy
**Pytanie:** Jeśli adresy IP przekazywane są bezpośrednio w danych aplikacji, a na routerze skonfigurowano NAT:
a) Usługa zadziała bez żadnych dodatkowych mechanizmów.
b) Usługa nie zadziała w żadnym wypadku.
c) Usługa zadziała, jeśli router ma włączoną dla niej funkcję ALG.
d) Usługa zadziała tylko przy użyciu portu UDP 4500.

**Poprawna odpowiedź:** **c)**
**Uzasadnienie:** ALG (Application Layer Gateway) pozwala routerowi modyfikować adresy IP ukryte wewnątrz danych aplikacji (np. w FTP czy SIP), co zapobiega niespójnościom po translacji nagłówków IP.
