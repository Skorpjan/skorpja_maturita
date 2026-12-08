#HS 
#school 
#maturita 
#networks
# Bezpečnost v Sítích LAN
- druhy útoků v LAN,
- druhy útoků na L2, možnosti předcházení útokům na LAN,
- zabezpečení přístupu na switche a routery.
# Druhy Útoků v LAN
## Rozdělení Útoků
- Pasivní
	- Útočník přímo neútočí
		- Sleduje provoz, zjišťuje dostupnost prvků...
- Aktivní
	- Útočník aktivně komunikuje s prvky a snaží se něčeho dosáhnout
## Útoky
- Sniffing
	- Pasivní
	- Zachytávání provozu, který by počítač normálně ignoroval
	- Například pomoci Wireshark
- Reconnaissance
	- Pasivní
	- Mapování sítě
	- Útočník zjišťuje , jaké zařízení jsou v síti
	- *Těžko sledovatelné jelikož nedělají nic podezřelého nebo speciálního*
- MitM
	- Aktivní
	- Útočník se vloží mezi komunikující prvky
	- ARP spoofing, DHCP spoofing, DNS spoofing...
- DoS/DDoS
	- Aktivní
	- Útok na dostupnost služby
- Útoky na autentizaci
	- Aktivní
	- Útoky na hesla, tokeny...
	- Například **brute force** nebo **slovníkové útoky** u hesel
- Útoky na důvěrnost a integritu
	- Aktivní
# Útoky na L2

| Útok                     | Popis                                                                   | Dopad                                 | Obrana                                                                           |
| ------------------------ | ----------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------- |
| MAC flooding             | Zahlcení MAC tabulky (switch flooduje rámce)                            | Útočník vidí veškerý provoz v síti    | port-security                                                                    |
| ARP spoofing (poisoning) | Falešné ARP reply (vede k otrávení ARP cache)                           | MitM, odposlech                       | DHCP snooping + DAI                                                              |
| DHCP starvation          | Vyčerpání DHCP poolu falešnými požadavky                                | Legitimní klienti nedostanou IP (DoS) | DHCP snooping                                                                    |
| DHCP spoofing            | Rogue DHCP server                                                       | Přesměrování provozu, MitM            | DHCP snooping                                                                    |
| VLAN hopping             | Přeskakování mezi VLANy (double tagging, switch spoofing — útok na DTP) | Přístup do izolovaných segmentů       | Vypnout DTP, nastavit access mode, tagovat nativní VLAN, změnit nativní vlan z 1 |
| STP manipulation         | Útočník se stane root bridge                                            | Přesměrování provozu, DoS, odposlech  | BPDU guard + Root guard                                                          |
| CDP/LLDP reconnaissance  | Získání informací o topologii z discovery protokolů                     | Usnadnění útoků                       | Vypnout discovery protokoly                                                      |

## Prevence
- Segmentace sítě do VLAN
- Port Security
	- Omezení počtu MAC adres za portem switche
	- Nastavení violation mode
		- Protect (zahazování neodpovídajících rámců)
		- Restrict (zahazování neodpovídajících rámců a zvyšuje counter)
		- Shutdown (přepnutí do error disabled)
	- Naučené MAC
		- Static, Dynamic, Dynamic sticky
	- Aging (inactive nebo absolute)
	- Prevence MAC flooding a MAC spoofing (hostitel se vydává za někoho jiného)
- DHCP snooping
	- Rozlišuje porty
		- Trusted (mohou posílat DHCPOFFER a DHCPACK)
		- Untrusted
	- Vytváří DHCP snooping binding table
		- Obsahuje MAC, IP, VLAN, port
	- Prevence DHCP spoofing a starvation
- Dynamic ARP Inspection (DAI)
	- Validace ARP paketů proti DHCP snooping databázi
	- Zahazuje nevalidní ARP pakety
	- Prevence ARP spoofing
	- Vyžaduje aktivní DHCP snooping
- *IP Source Guard*
	- *Filtruje provoz podle IP+MAC vazby z DHCP snooping tabulky*
	- *Prevence IP spoofingu*
- BPDU Guard
	- Na access portech blokuje příjem BPDU rámců
	- Při porušení přejde do error disabled stavu
- Root Guard
	- Zabraňuje portu stát se root portem
	- Chrání pozici legitimního root bridge
# Zabezpečení Přístupu na Cisco Switche a Routery
## Fyzická Bezpečnost
- Uzamknout zařízení na bezpečném místě
- Zabezpečení konzolového portu
	- Password, secret...
## Základní Zabezpečení
- Oddělená management VLAN
	- Pro oddělení běžného provozu od správy
- Heslo (privilegovaný režim)
	- `enable secret <password>`
	- `service password-encryption` (šifruje hesla v running configu)
- Heslo (konzolový port)
```
line console 0
password <password>
login
exec-timeout 5 0 // odhlášení po 5 minutách
```
- Heslo (VTY)
```
line vty 0 15
login local
transport input ssh // pouze SSH
exec-timeout 5 0
access-class VTY_ACL in // ACL na VTY
```
- SSH konfigurace
	- Nutné mít hostname a domain name
```
crypto key generate rsa modulus 2048
ip ssh version 2
username admin secret <password>
```
## Pokročilé Zabezpečení
- Lokální uživatelé s privilege levels
```
username <name> privilege <level> secret <password>
privilege exec leve <level> show running-config // přiřazení úrovně příkazu
```
- AAA
	- Centrální správa uživatelů
	- Logování přístupu mimo samotné zařízení
	- RADIUS nebo TACACS+
