---
tags: [acl, wildcard_mask, routing, zabezpieczenia, egzamin]
---

# Listy ACL i Maski Odwrócone

## Definicja / Zasada działania
**ACL (Access Control List)** to listy kontroli dostępu używane na routerach do filtrowania ruchu sieciowego (przepuszczania lub blokowania pakietów).
- **Standardowe ACL:** Filtrują ruch wyłącznie na podstawie **źródłowego adresu IP**.
- **Rozszerzone ACL:** Filtrują ruch na podstawie źródłowego i docelowego adresu IP, typu protokołu (TCP, UDP, ICMP) oraz portów źródłowych/docelowych.

### Wildcard Mask (Maska odwrócona):
Używana w ACL do określania, które bity adresu IP mają być sprawdzane. Działa odwrotnie do maski podsieci:
- Bit **`0`** w masce odwróconej oznacza: **sprawdź** wartość odpowiadającego bitu w adresie IP (musi być identyczna).
- Bit **`1`** w masce odwróconej oznacza: **zignoruj** wartość bitu (może być dowolna).
- Przykład: Dla podsieci o masce `255.255.255.0` maska odwrócona wynosi `0.0.0.255`.

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Adresy L3: [[Adresacja IPv4]]
- Decyzje: [[Routing - Podstawy]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Implicit Deny Any (Niejawne odrzucenie wszystkiego):** Każda lista ACL kończy się niewidoczną, domyślną regułą odrzucającą cały ruch (`deny any` / `deny ip any any`). Jeśli pakiet nie dopasuje się do żadnej zdefiniowanej reguły, zostanie **odrzucony**! Każda lista ACL musi mieć przynajmniej jedną regułę typu `permit`.
> 2. **Działanie Wildcard:** Zapamiętaj regułę: **Zero sprawdza (musi pasować), Jedynka ignoruje**. Bardzo często w testach pojawiają się pytania weryfikujące tę definicję w sposób opisowy.

## Przykładowe pytanie z bazy
**Pytanie:** W masce odwróconej (Wildcard mask) używanej w konfiguracji list ACL bit o wartości 0 oznacza:
a) Dowolną wartość bitu w adresie IP (ignoruj).
b) Konieczność dokładnego dopasowania bitu w adresie IP.
c) Że adres IP należy do klasy A.
d) Że pakiet zostanie odrzucony przez regułę Implicit Deny.

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** Bity maski odwróconej ustawione na 0 nakazują routerowi porównanie odpowiadających im bitów w testowanym pakiecie z adresem podanym w regule ACL.
