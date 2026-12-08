#HS 
#school 
#maturita 
#networks 
# Základní Principy Fungování Počítačových Sítí
- popis přenosu dat mezi koncovými sítěmi prostřednictvím internetu,
- síťové modely ISO/OSI a TCP/IP a jejich protokoly,
- druhy síťových prvků, jejich funkce a použití.
# Účel Počítačových Sítí
- Propojení více zařízení za účelem sdílení prostředků a komunikace
## Použití
- Sdílení dat, informací a HW prostředků
- Komunikace
- Centralizovaná správa a zálohování
- Poskytování služeb (web, volání)
- Přístup ke vzdáleným službám
# Přenos Dat Mezi Sítěmi
## Základní Princip
- Data se posílají po částech (v paketech)
	- Paket má v hlavičce informace o příjemci a odesílateli
## Cesta Paketu Internetem
1) Uživatel dá do prohlížeče adresu webu
	1) Adresa se pomocí DNS přeloží na IP adresu
2) Hostitel kontaktuje server
	1) Data vyšší vrstvy OSI modelu se rozdělí na segmenty a vytvoří pakety s cílovou IP adresou webového serveru
	2) Náš hostitel využije výchozí brány (našeho routeru)
		1) Aby získal jeho IP adresu, využije se ARP
	3) Na linkovém segmentu se data přenáší v rámcích
		- Rámce se při přechodu mezi linkovými segmenty mění
			- MAC adresy jsou vlastní pro linkový segment, zatímco IP adresy jsou unikátní po celém světě
	4) Router provádí routing a přeposílá paket ISP
	5) V internetu se paket routuje a hledá cestu k destinaci
		- *Každý router routuje sám za sebe*
3) Navazuje se spojení s webovým serverem
4) Webový server nám posílá data webové stránky
5) Ukončuje se spojení
## Parametry Potřebné pro Komunikaci
- IP adresa
	- Síťová a hostitelská část
	- Dvě verze
		- 4
			- 32 bitů
		- 6
			- 128 bitů
- Maska podsítě
- Výchozí brána
- Adresa DNS (Domain Name System) serveru
	- Kontaktuje se naše DNS, které může a nemusí znát překlad
		- Pokud ho nezná, posílá se dotaz na root servery, který nás přesměrují na TLD (Top Level Domain) servery, které nás postupně odkážou dál
		- Poslední autoritativní name server vrátí A nebo AAAA záznam s IP
- Dále
	- MAC adresa
		- 48 bitů
		- OUI (výrobce)
		- EUI (konkrétní zařízení)
# *Typy Sítí dle Velikosti*
- *PAN (Personal Area Network)*
	- *Vlastní zařízení (mobil, sluchátka, hodinky)*
	- *Bluetooth, zigbee*
	- *metry až nižší desítky metrů*
- *LAN (Local Area Network)*
	- *Domácí síť, kancelář...*
	- *Ethernet, Wi-Fi*
	- *Až stovky metrů*
	- *WLAN — Wireless LAN*
- *CAN (Campus Area Network)*
	- *Více LAN*
- *MAN*
	- *Metropolitan Area Network*
	- *Propojuje LAN*
- *WAN*
	- *Wide Area Network*
	- *Mezi městy, kontinenty...*
# Síťové Modely ISO OSI a TCP/IP
- OSI je teoretický model
- TCP/IP je skutečná implementace
	- TCP/IP vznikl dříve než OSI
## ISO OSI 
- 4 až 7 jsou vrstvy hostitelů
- 1 až 3 jsou vrstvy média

| Číslo | Vrstva                    | Význam                                                                                                           |
| ----- | ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 7     | Aplikační                 | - Rozhraní uživatele<br>- Funkce: Interakce s aplikacemi...<br>- HTTP, FTP, SMPT, DHCP                           |
| 6     | Prezentační *a šifrování* | - Formátování, šifrování<br>- Funkce: Kódování, šifrování, komprese, konverze formátů<br>- JPEG...               |
| 5     | Relační (Session)         | - Správa spojení<br>- Funkce: Ustanovení, udržování a ukončení spojení<br>- NetBIOS                              |
| 4     | Transportní               | - Komunikace mezi aplikacemi<br>- Funkce: Segmentace, řízení toku, kontrola chyb<br>- TCP, UDP                   |
| 3     | Síťová                    | - Komunikace mezi hostiteli a jejich adresace<br>- Funkce: Routing, fragmentace, adresace<br>- IP, ICMP, OSPF... |
| 2     | Linková (Spojová)         | - Přenos mezi sousedy<br>- Funkce: Adresace uzlů v lokální síti, detekce chyb<br>- Ethernet, Wi-Fi               |
| 1     | Fyzická                   | - Elektrické signály<br>- Funkce: Kódování, modulace<br>- 100 BASE-TX, fastethernet, gigabit...                  |

## TCP/IP

| Číslo | Vrstva                                    | OSI Vrstvy |
| ----- | ----------------------------------------- | ---------- |
| 4     | Aplikační                                 | 5, 6 a 7   |
| 3     | Transportní                               | 4          |
| 2     | Internetová                               | 3          |
| 1     | Vrstva síťového přístupu (Network Access) | 1 a 2      |

# Síťové Prvky
## Aktivní
- Uživatelská zařízení
	- NIC (Network Interface Card) nebo WNIC
- Hub
	- 1. vrstva OSI
	- Rozesílá příchozí signál do všech portů
- Switch
	- 2. vrstva OSI
	- Pracuje s MAC adresami
	- Rozděluje kolizní doménu
	- Efektivnější než hub (jakmile zná dostatek MAC adres)
- Router
	- 3. vrstva OSI
	- Pracuje s IP adresami
- AP (Access Point)
	- 3. vrstva OSI
	- Rozšíření Wi-Fi sítě
- Modem
	- Převod digitálního signálu na analog a obráceně
		- Převod signálů mezi dvěma médii
	- 1. vrstva OSI
## Pasivní
- Kabeláž
	- Kroucená dvojlinka (STP, UTP...)
	- Koax
	- Optický kabel
		- Mnohovidová
		- Jednovidová
- Bezdrát
- Konektory a zásuvky
	- RJ45, RJ11 (telefonní kabel)
	- Koaxiál (BNC, AUI, N, F)
	- Adaptéry pro optiku (SFP, XFP...)