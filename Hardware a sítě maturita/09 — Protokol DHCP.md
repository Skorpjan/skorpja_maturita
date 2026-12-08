#HS 
#school 
#maturita 
#networks 
# Protokol DHCP
- význam služby DHCP,
- průběh komunikace v DHCPv4,
- průběh komunikace v DHCPv6.
# Význam Služby DHCP
## Metody Přidělení Síťových Parametrů
- Staticky
- Dynamicky
- Automaticky (APIPA, SLAAC)
## Informace
- Dynamic Host Configuration Protocol
	- Protokol aplikační vrstvy
		- UDP (kvůli broadcastu)
			- DHCPv4
				- Server: port 67
				- Klient: port 68
			- DHCPv6
				- Server: port 547
				- Klient: port 546
- Dynamická konfigurace síťových rozhraní hostitelů v místní síti
	- Parametry jsou Options
	- Centrální správa IP adres
- *Nástupce BOOTP roku 1993*
- Klient obdrží pronájem adresy na určitou dobu
- Je možné mít víc DHCP serverů
- DHCP Relay Agent
	- Prostředník v komunikaci mezi klientem a serverem
	- Pro obsluhu více podsítí jedním DHCP serverem
## Options
- IP adresa
- Maska podsítě
- Výchozí brána
- Název domény
- IP adresy DNS serverů
- Doba pronájmu
- Hostname
- Log server
- NTP server
- Adresa TFTP serveru pro PXE (boot ze sítě)
- Vendor-specific information
	- VoIP Gateway pro IP telefony
- ARP cache timeout
- Ethernet encapsulation
- ...
## Útoky
- DHCP Starvation
	- DoS pro připojující se klienty
	- Vyčerpání dostupných adres v rozsahu serveru
	- Obrana: DHCP Snooping s limitem počtu žádostí, port security (omezení MAC adres na port)
- DHCP Spoofing
	- Falešný DHCP server
	- Vydává falešné nabídky
		- IP adres — DoS
		- Default gateway — MITM
		- DNS server — DNS poisoning
	- Často kombinován s DHCP Starvation pro vyčerpání rozsahů legitimních serverů
	- Obrana: DHCP Snooping (důvěryhodné porty na switchi)
## Typy Alokace
- Statická
	- Nebude se měnit, nevyprší...
		- Klient při vyžádání adresy vždy dostane tu samou (podle MAC)
	- Pro default gateway, server...
- Dynamická
# Komunikace v DHCPv4
## Získání Konfigurace
1) DHCPDISCOVER (Klient > Server)
	- Zdroj: `0.0.0.0`
	- Cíl: Broadcast (neví, jakou adresu server má)
	- Obsahuje vlastní MAC adresu
2) DHCPOFFER (Server > Klient)
	- Server odesílá nabídku s adresou a vytváří záznam
	- Unicast nebo broadcast (záleží na flag, kterou nastaví klient u DHCPDISCOVER)
3) DHCPREQUEST (Klient > Server)
	- Pokud je v síti více serverů, klient si vybere jednu příchozí
	- Po nastavení odesílá DHCPREQUEST jako broadcast, aby všechny servery věděli, jakou konfiguraci si vybral
		- Potvrzení serveru a odmítnutí ostatních (uvolní si rezervaci)
4) DHCPACK (Server > Klient)
	- *Server může verifikovat pronajaté informace pomocí ICMP ping zprávy (aby zjistil, zda adresa není použita) (?)*
	- Unicast nebo broadcast
		- Duplikát DHCPOFFER až na změněné pole `message type`
- DHCPNAK (Server > Klient)
	- Opak ACK
- Klient po přijetí adresace může poslat DHCPDECLINE
## Obnovení Pronájmu
1) DHCPREQUEST (Klient > Server)
	- Unicast k serveru
2) DHCPACK (Server > Klient)
	- Pokud nedojde ve stanoveném čase k potvrzení, klient si žádá o novou adresu
# Komunikace v DHCPv6
## Způsoby Přidělení Konfigurace
- SLAAC, Stateless DHCP, Stateful DHCP
## SLAAC
- Automatická konfigurace IPv6 adres
- Decentralizovaný a stateless
- RS a RA zprávy + DAD
	- RS
		- Odesílá klient na `ff02::2`
	- RA
		- Odpovídá router
		- Obsahuje options
			- Prefix information (prefix a délka)
			- DNS server
		- Default gateway (Zdroj RA)
		- FLAG A (SLAAC)
	- DAD (Duplicate Address Detection)
		- Pomocí NS ověří, zda je adresa použita
		- Pokud nepřijde NA, adresu použije
		- Mělo by se použít vždy (i u Stateful DHCPv6)
- Klient si generuje Interface ID
	- Náhodně
	- EUI-64
		- Použije MAC adresu
		- Doprostřed vloží `fffe`
		- Otočí sedmý bit
		- Riziko ochrany soukromí
## Stateless DHCPv6
- DHCPv6 server poskytuje pouze informace identické pro všechny klienty
	- Other config
- Server nespravuje stavové informace
- Proběhne SLAAC s flagem O a A
- Klient si adresu generuje sám
## Stateful DHCPv6
- Nemá moc podpory (například v Android)
- DHCPv6 spravuje vše, až na default gateway (stále z RA zprávy)
- Proběhne SLAAC s flagem M (Managed)
### Komunikace
1) SOLIC
	- Klient vyzve server k přidělení adresy
	- Multicast all-DHCPv6-servers (`ff02::1:2`)
2) ADVERTISE
	- Server(y) nabídne(ou) adresy
3) REQUEST
	- Klient si vybere adresu a vyžádá si ji
4) REPLY
	- Server výběr akceptuje