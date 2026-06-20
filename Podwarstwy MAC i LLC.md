---
tags: [warstwa_2, mac, llc, ieee_802, medium, egzamin]
---

# Podwarstwy MAC i LLC

## Definicja / Zasada działania
Warstwa łącza danych (druga warstwa modelu ISO/OSI) w standardach IEEE 802 została podzielona na dwie podwarstwy:
1. **LLC (Logical Link Control - IEEE 802.2):** Wyższa podwarstwa. Odpowiada za identyfikację protokołów warstwy sieciowej, tworzenie ramek oraz kontrolę błędów i przepływu. Jest całkowicie **niezależna od medium fizycznego**.
2. **MAC (Media Access Control):** Niższa podwarstwa. Odpowiada za adresowanie fizyczne (adresy MAC) oraz dostęp do medium transmisyjnego. Jest **zależna od medium fizycznego** (inna dla Ethernet 802.3, inna dla Wi-Fi 802.11).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Modele: [[Model ISO-OSI vs TCP-IP]]
- Protokoły: [[CSMA-CD]], [[Przełączanie w LAN]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Niezależność LLC:** Zapamiętaj na 100% – podwarstwa **LLC spełnia funkcje niezależne od medium fizycznego**, podczas gdy podwarstwa **MAC jest ściśle powiązana z fizycznym medium**. To bardzo częste pytanie testowe z zamienionymi definicjami!
> 2. **Adresy MAC:** Są to adresy płaskie (niehierarchiczne), mają długość 48 bitów i są fabrycznie wypalane w karcie sieciowej przez producenta (pierwsze 24 bity to kod producenta - OUI).

## Przykładowe pytanie z bazy
**Pytanie:** Podwarstwa Logical Link Control (LLC) warstwy łącza danych spełnia funkcje niezależne od medium fizycznego. 
a) Prawda
b) Fałsz

**Poprawna odpowiedź:** **a)**
**Uzasadnienie:** Taki jest cel podziału warstwy 2 – LLC udostępnia jednolity interfejs dla warstwy sieciowej (np. IP), niezależnie od tego, czy fizycznie dane lecą przez światłowód, skrętka czy fale radiowe.
