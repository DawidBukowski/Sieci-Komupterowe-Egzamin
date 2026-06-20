---
tags: [udp, warstwa_transportowa, bezpołączeniowy, datagram, narzut, egzamin]
---

# Protokół UDP

## Definicja / Zasada działania
**UDP (User Datagram Protocol)** to bezpołączeniowy, zawodny protokół warstwy transportowej. Przesyła dane w postaci niezależnych **datagramów**. 
- Nie gwarantuje dostarczenia danych ani ich kolejności.
- Nie stosuje potwierdzeń (ACK) ani kontroli przepływu.
- **Niski narzut:** Nagłówek UDP ma stałą długość wynoszącą zaledwie **8 bajtów** (w porównaniu do min. 20 bajtów w TCP).

## Powiązania
- Spis treści: [[Sieci Komputerowe - Map of Content (MoC)]]
- Modele: [[Model ISO-OSI vs TCP-IP]]
- Alternatywa: [[Protokół TCP]]
- Protokoły wyższe: [[DHCP]], [[Dostarczanie Międzyprocesowe i DNS]]

> [!IMPORTANT] **Haczyki Egzaminacyjne (KRYTYCZNE)**
> 1. **Długość nagłówka UDP:** Stałe **8 bajtów** (składa się z 4 pól po 2 bajty: Port źródłowy, Port docelowy, Długość, Suma kontrolna). To bardzo częste pytanie liczbowe.
> 2. **Kto nie używa UDP:** Zapamiętaj, że protokół **FTP** korzysta z niezawodnego transportu TCP (porty 20, 21). UDP jest używane m.in. przez DNS (port 53), DHCP (porty 67/68), TFTP (port 69) oraz SNMP (port 161).
> 3. **Definicja niezawodności:** UDP jest klasyfikowany jako protokół **zawodny i niestosujący potwierdzeń**. Służy tam, gdzie zależy nam na braku opóźnień (VOIP, wideo streaming).

## Przykładowe pytanie z bazy
**Pytanie:** Wskaż prawdziwe stwierdzenie o protokole UDP:
a) Jest zorientowany połączeniowo i gwarantuje dostarczenie danych.
b) Jest zawodny i nie stosuje potwierdzeń.
c) Posiada nagłówek o minimalnej wielkości 20 bajtów.
d) Jest używany do transmisji danych w usłudze FTP.

**Poprawna odpowiedź:** **b)**
**Uzasadnienie:** UDP nie nawiązuje sesji przed wysłaniem danych (bezpołączeniowy) i nie weryfikuje czy odbiorca odebrał pakiety (brak potwierdzeń), dzięki czemu nie generuje opóźnień.
