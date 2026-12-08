#HS 
#networks 
#maturita 
#school 
# Ethernet
- charakteristika Ethernetu, rámec Ethernetu
- MAC adresy – formát, druhy,
- ARP,
- switch — základní principy, metody předávání rámců
# Charakteristika Ethernetu
- Pracuje na 1. a 2. vrstvě ISO OSI a na 1. TCP/IP
- Standardy IEEE 802.3 a 802.2
	- Podrvstvy
		- LLC sublayer
		- MAC sublayer
- Datová jednotka je rámec
	- Adresace fyzická (MAC)
- Zapouzdřuje PDU vyšší vrstvy (pakety) do rámců
- Rámce mají různé druhy
# Rámec Ethernetu
## Dělení Podle Typu
- Ethernet II
	- Dominantní
- Novel raw IEEE 802.3
- IEEE 802.2 Logical Link Control (LLC)
- IEEE 802.2 Subnet Access Protocol SNAP
## Dělení Podle Velikosti
- Standardní
	- 64 až 1518 oktetů
		- Payload má 1500
- Jumbo rámce
	- Větší
	- Není podporován všemi prvky standardně
- Runt rámec
	- Méně než 64
	- Neplatný/chybný rámec
## Struktura
- Preamble (SFD)
	- 8 bajtů
	- Informace o začátku ethernetového rámce pro synchronizaci
- Destination MAC
- Source MAC
- 802.1Q tag
	- 4 bajty
	- Číslo VLAN
	- Součástí pouze pokud se jedná o 802.1Q rámec (obsahuje VLAN ID)
	- Tag se vkládá při vstupu na trunk interface podle
		- Nativní VLAN
		- Čísla VLAN interface, kterým se rámec dostal ke switchi
	- Obsahuje
		- Type
			- Samé jako EtherType
			- `0x8100`
		- User priority
			- 3 bity
			- Pro QoS
		- Canonical Format Identifier (CFI)
			- Umožňuje přenášet token ring rámce ethernetem
			- V dnešní době legacy (vždy 0)
		- VLAN ID
- Ethertype/length
	- Ethertype
		- Pouze v Ethernet II
		- Určuje protokol vyšší vrstvy
	- Length
		- Pro případ ostatních typů (velikost payloadu)
- Payload
	- 42/46 až 1500 bajtů
		- Kvůli nepovinné přítomnosti tagu
- Checksum (FCS)
	- 4 bajty
	- Hash pro zajištění integrity rámce
	- CRC
- Mezera pro označení ukončení rámce
	- 12 bajtů
# MAC Adresy
## Struktura a Formát
- 48 bitů
	- 6 oktetů
- Je zapsána hexadecimálně
	- Každý oktet 2 hexadecimální znaky
- Prvních 24 bitů OUI
	- Unikátní identifikátor organizace výrobce vydávaný od IEEE
	- Také se používá pro identifikaci virtuálních MAC, multicast...
- Zbylých 24 bitů EUI
	- Různé pro jednotlivá zařízení
	- Neunikátnosti v rámci jedné sítě může být zneužito
## Druhy
- Unicast
	- Jedinečná
	- Adresuje jedno zařízení
- Virtuální
	- Používaná virtuálními síťovými rozhraními
	- Rozsahy
		- `x2:xx:xx:xx:xx:xx`
		- `x6:xx:xx:xx:xx:xx`
		- `xA:xx:xx:xx:xx:xx`
		- `xE:xx:xx:xx:xx:xx`
- Multicast
	- Multicastový rámec přijímá pouze skupina zařízení přihlášených do určité multicastové skupiny
	- Switch posílá na všechny porty kromě příchozího (flooding)
	- Rozsah
		- IPv4 — `01:00:5e:00:00:00` až `01:00:5e:7f:ff:ff`
		- IPv6 — `33:33:xx:xx:xx:xx`
- Broadcast
	- `ff:ff:ff:ff:ff:ff`
	- Flooding
	- Router nepřeposílá (na routeru končí broadcast doména)
# ARP
## Charakteristika
- Protokol 2. až 3. vrstvy ISO OSI modelu
- Překlad IP adres na MAC
- Přeložené údaje se krátkodobě ukládají do ARP tabulky
## Zprávy a Proces
- ARP Request
	- Odesílá se jako broadcast na adresu `ff:ff:ff:ff:ff:ff`
	- Switch provede flooding na všechny porty kromě příchozího
	- Všechna zařízení ho přijmou, ale odpovídá pouze hostitel s danou IP
- ARP Reply
	- Odpovídá jen zařízení, které má dotazovanou IPv4 adresu
	- Odpověď se odesílá jako unicast na MAC adresu tazatele
	- Tazatel si odpověď zapíše do své ARP tabulky
## Struktura
![[Pasted image 20260428215049.png]]
- Odesílatel vždy specifická AMC
- Pole operation určuje, zda se jedná o request nebo reply
## ARP Tabulka
- Výpis
	- Windows/Linux `arp -a`
	- Cisco `show ip arp`
- Záznamy nejsou trvalé
- Lze přidávat i mazat záznamy manuálně
## Útoky
- ARP spoofing
	- Útoky
		- MITM
			- Útočník posílá nevyžádané ARP requesty nebo reply či gratuitous ARP s účelem přepsat cizí ARP tabulku tak, aby provoz určený pro specifickou IP adresu šel útočníkovi (nalříklad pro MITM s routerem)
		- DoS
			- Podobné jako MITM, ale komunikaci akorát zahazujeme
	- Obrana
		- DAI (Dynamic ARP Inspection)
			- Požadavkem je DHCP server a snooping pro ověřování a provázání MAC a IP
# Switch
## Princip
- Pracuje s MAC adresami
- Přepíná v rámci lokálního segmentu
- MAC (CAM) tabulka
	- Rámce posílá pouze ze specifických interfejsů (nebo dělá flooding)
- Switche s podporou 802.1Q podporují switching několika segmentů zároveň, ovšem bez komunikace mezi nimi
- Postup
	1) Switch přijme rámec
	2) Zkontroluje destination MAC a porovná ji s tabulkou CUM
	3) Pokud adresu zná, pošle je na daný inteface
	4) Pokud adresu nezná, provede flooding
## MAC Tabulka
- Informace o naučených MAC adresách a jim příslušným interfacům s VLAN ID
- Získává záznamy na základě provozu skrze switch
	- Ukládá si zdrojové adresy z příchozích rámců a interfacy
- Omezená velikost
	- *Lze na ni útočit (MAC flooding)*
	- *Při zaplnění začne pracovat jako "hub"*
## Metody Switchingu
- Store and Forward
	- Celý rámec se nejprve přijme a zkontroluje (CRC)
	- Switch jej přepne na správný interface
- Cut-through
	- Rámec je přeposlán ještě před přijetím celé délky
	- Může propouštět rámce s chybami
	- Dělíme
		- Fast-forward
			- Načítá pouze to nutné (destination MAC)
			- Nekontroluje
		- Fragment-free
			- Načítá se pouze minimální délka rámce
			- Kontroluje se pouze první část (64 oktetů)