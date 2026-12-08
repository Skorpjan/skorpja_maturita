#maturita 
#HS 
#school 
#networks 
# Protokoly Transportní Vrstvy
- účel, funkce transportní vrstvy, protokoly transportní vrstvy,
- porty aplikací,
- 3-way handshake a ukončení spojení,
- možnosti zneužití protokolů transportní vrstvy pro síťové útoky.
# Charakteristika Transportní Vrstvy
- 4. Vrstva OSI modelu
- Adresace prováděna pomocí čísel portů
	- IP+port -> Socket `IP:Port`
- Datovou jednotkou jsou segmenty nebo datagramy
## Účel
- Komunikace mezi aplikacemi (často na různých hostitelích)
## Funkce
- Sledování jednotlivých relací, identifikace aplikací a správa komunikačních kanálů
	- Řízení toku
		- TCP může využít klouzavého okénka, případně může odesílatel přizpůsobit output podle toho, jak často musí znovu posílat určité segmenty
- Multiplexing
	- Zabraňuje využití celé šířky pásma při komunikaci
	- Slučuje komunikaci více aplikací na jednom hostiteli dohromady
		- Označuje komunikaci porty a slučuje do jednoho datového toku
- Segmentace dat
	- Zapouzdření dat aplikací
## Protokoly
- Hlavní jsou TCP a UDP
	- *Existuje i QUIC a někdy lidé uvažují i TLS*
### TCP (Transmission Control Protocol)
- Segmenty
	- Číslovány sekvenčními čísly
		- Čísla představují pořadí bajtu, kterým segment začíná
- Zajišťuje spolehlivou a spojovou komunikaci
	- Je třeba navázat spojení
	- Data posílána znovu, pokud nebyla doručena
	- Data jsou správně sestavena
	- *Možnost SACK (Selective ACK), u které si přijímající strana řekne o nedoručená sekvenční čísla*
- Nepoužitelné na broadcast/multicast, nemusí být vhodné pro request-response...
- Příklady využití: HTTP (do verze 2), SSH, SMTP...
	- Když je potřeba garance doručení
#### Hlavička Protokolu TCP
<head>
<!-- Made With: https://www.tablesgenerator.com/html_tables#-->
<style>
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-0lax{text-align:left;vertical-align:top}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
</style>
</head>
<table class="tg" style="undefined;table-layout: fixed; width: 100%"><colgroup>
<col style="width: 16.666666%">
<col style="width: 16.666666%">
<col style="width: 16.666666%">
<col style="width: 50%">
</colgroup>
<tbody>
  <tr>
    <td class="tg-0lax" colspan="3">Source Port (16 bitů)</td>
    <td class="tg-0pky">Destination Port (16 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="4">Sequence Number (32 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="4">Acknowledgement Number (32 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax">Header length (4 bity)</td>
    <td class="tg-0lax">Reserved (6 bitů)</td>
    <td class="tg-0pky">Control bits (6 bitů)</td>
    <td class="tg-0pky">Window Size (16 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="3">Checksum (16 bitů)</td>
    <td class="tg-0pky">Urgent (16 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="4">Options (0 nebo 3 &times 32 bitů, pokud nějaké jsou)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="4">Application Layer Data</td>
  </tr>
</tbody>
</table>
#### Pole Hlavičky Protokolu TCP

| Pole                       | Popis                                                                          |
| -------------------------- | ------------------------------------------------------------------------------ |
| **Source Port**            |                                                                                |
| **Destination Port**       |                                                                                |
| **Sequence Number**        | Číslo segmentu pro následné sestavení dat ve správném pořadí                   |
| **Acknowledgmeent Number** | Indikuje že data byla přijata a oznamuje zdroji, jaká následující data očekává |
| Header Length              |                                                                                |
| **Control bits**           | Význam daného segmentu (SYN, ACK, URG, RST, FIN, PSH)                          |
| **Window Size**            | Počet bajtů, které mohou být přijaty v jednom okamžiku                         |
| **Checksum**               | Ověření hlavičky segmentu a dat — upozornění na chyby                          |
| Urgent                     | Indikuje, zda a jak moc jsou data urgentní nebo ne                             |
| Options                    | Nepovinné pole s dodatečnými informacemi                                       |
### UDP (User Datagram Protocol)
- Jednodušší než TCP
- Datagramy
- Nezajišťuje spolehlivou komunikaci, nenavazuje spojení
	- Rovnou posílá data a negarantuje doručení
	- Případné sestavení dat do původní podoby musí řešit vyšší vrstva
- Zdroj není informován o kapacitách cíle
- Používán protokoly, kde je potřeba zajistit rychlost, případně je spolehlivost implementována samotnými protokoly (TFTP), nebo u některých request-response protokolů, nebo tam, kde používáme broadcast/multicast
	- LDAP, NTP, DHCP, VoIP, streaming videí
#### Hlavička UDP
<head>
<style>
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
</head>
<table class="tg" style="undefined;table-layout: fixed; width: 100%"><colgroup>
<col style="width: 50%">
<col style="width: 50%">
</colgroup>
<tbody>
  <tr>
    <td class="tg-0lax">Source Port (16 bitů)</td>
    <td class="tg-0lax">Destination Port (16 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax">Length (16 bitů)</td>
    <td class="tg-0lax">Checksum (16 bitů)</td>
  </tr>
  <tr>
    <td class="tg-0lax" colspan="2">Application Layer Data</td>
  </tr>
</tbody>
</table>
# Porty Aplikací
- Celkový rozsah je 0 až 65535 (tedy 16 bitů)
	- Well known porty jsou 0 až 1023
		- Běžné známé a obecně používané porty
	- Registered porty jsou 1024 až 49151
		- Porty, které třetím stranám registruje IANA
	- Dynamic porty jsou 49152 až 65535
		- Nikdo si je nemůže přivlastnit a slouží pro krátkodobá dynamická spojení pro jednotlivé aplikace na hostitelském zařízení

| Port | Protokol                    | Služba                      |
| ---- | --------------------------- | --------------------------- |
| 20   | TCP                         | FTP Data                    |
| 21   | TCP                         | FTP Control                 |
| 22   | TCP                         | SSH                         |
| 23   | TCP                         | Telnet                      |
| 25   | TCP                         | SMTP                        |
| 53   | TCP/UDP                     | DNS                         |
| 67   | UDP                         | DHCP Server                 |
| 68   | UDP                         | DHCP Client                 |
| 69   | UDP                         | TFTP                        |
| 80   | TCP/UDP/SCTP                | HTTP                        |
| 110  | TCP                         | POP3                        |
| 143  | TCP                         | IMAP                        |
| 161  | UDP                         | SNMP                        |
| 443  | TCP/UDP/SCTP                | HTTPS                       |
| 445  | TCP/(UDP pro AD ale ne SMB) | SMB (a AD a Windows shares) |
| 3389 | TCP/UDP                     | RDP                         |
| 8080 | TCP/UDP                     | HTTP Alternative            |
| 8443 | Není oficiální (TCP)        | HTTPS Alternative           |

# TCP Komunikace
## Three Way Handshake
```mermaid
sequenceDiagram
A->>B: SYN (SEQ=100 CTL=SYN)
B->>A: SYN, ACK (SEQ=300 ACK=101 CTL=SYN,ACK)
A->>B: ACK (SEQ=101 ACK=301 CTL=ACK)
```
## Ukončení Spojení
```mermaid
sequenceDiagram
A->>B: FIN
B->>A: ACK
B->>A: FIN
A->>B: ACK
```
# Síťové Útoky
## TCP SYN Flood Attack
- DoS
- Lze využít SYN zpráv pro vytvoření a nedokončení velkého množství spojení
## TCP Reset Attack
- DoS
- Princip ukončování spojení v TCP
- Útočník spoofuje adresu (web serveru) a na koncové zařízení pošle s touto adresou zprávu obsahující RST, který ukončí komunikaci
## TCP Session Hijacking
- Spoofuje adresu a port hostitele a předpovídá následující sekvenční číslo (špatně se dělá)
- Útočník může měnit obsah, ale nemůže data přijímat
## UDP Flood Attack
- DoS
- Zasílá se co nejvíc datagramů na všechny možné porty
	- Server většinou odpoví ICMP port unreachable
- Dobré používat se spoofed adresou