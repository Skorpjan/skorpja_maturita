
#HS 
#school 
#maturita 
#networks 
# VPN a IPsec
- účel a výhody použití VPN,
- typy VPN,
- IPsec – charakteristika.
# Účel a Výhody Použití VPN
## Účel VPN
- Hlavní účel
	- Propojení dvou míst pro přístup ke společným službám
- VPN mohou šifrovat data při přenosu veřejnou sítí
	- Nejsou tak potřebné privátní sítě WAN
## Výhody VPN
- Úspora nákladů
	- Není potřeba využívat privátní WAN
- Bezpečnost
	- Šifrovaný provoz, ověření
- Škálovatelnost
	- Oproti WAN může být použita v podstatě odkudkoliv
- Kompatibilita
	- IP protokol je nezávislý na fyzickém médiu
# Typy VPN
## Podle Přístupu
- Remote-Access VPN
	- Dovolují připojení vzdáleným uživatelům pomocí šifrovaného tunelu
	- VPN tunel se vytváří dynamicky
	- Určití klienti mohou mít přístup k určitým zdrojům
	- IPsec nebo SSL
		- IPsec je bezpečnější ale složitější na použití
	- Clientless VPN
		- Webový prohlížeč s SSL
			- Dnes většinou TLS (Transport Layer Security)
			- SSL používá PKI (Public Key Infrastructure) a digitální certifikáty pro ověření
	- Client-based VPN
		- Nutná instalace klientského SW

| Vlastnost            | IPsec                                                                      | SSL/TLS                                             |
| -------------------- | -------------------------------------------------------------------------- | --------------------------------------------------- |
| Podporované aplikace | Všechny IP-based aplikace                                                  | Web a file sharing                                  |
| Autentizace          | Silná (two-way autentizace se sdílenými klíči nebo digitálními certifkáty) | Střední (one-way nebo two-way autentizace)          |
| Síla šifrování       | Silná (56 až 256 bitů klíče)                                               | Střední až silná (40 až 256 bitů klíče)             |
| Složitost připojení  | Střední (vyžaduje klienta)                                                 | Nízká (vyžaduje webový prohlížeč)                   |
| Možnosti připojení   | Limitované (pouze specifická zařízení se specifickou konfigurací)          | Extenzivní (všechna zařízení s webovým prohlížečem) |

- Site-to-Site VPN
	- Spojení dvou sítí přes veřejnou síť (například 2 pobočky)
	- Provoz šifrován mezi dvě zařízeními VPN Gateway
	- Typicky IPsec
	- Hostitelé o VPN neví
## Podle Správy
- Enterprise-Managed
	- Firmy si spravují samy
	- Site-to-Site
	- Remote-Access
- Service Provider-Managed
	- Vytvářeny a spravovány v síti poskytovatele
	- MPLS (Multiprotocol Label Switching)
		- Vytváří bezpečné kanály mezi firemními budovami
		- Layer 3
			- ISP je součástí routingu zákazníka
		- Layer 2
			- ISP není součástí routingu
			- VPLS (Virtual Private LAN Service)
			- Emulace Ethernet multiaccess LAN segmentu na MPLS
	- Legacy řešení
		- Frame Relay, Asynchronous Transfer Mode (ATM)
## *Protokoly*
### *GRE*
- *Generic Routing Encapsulation*
- *V Site-to-Site*
- *Nepodporuje šifrování (zapouzdřuje se do IPsecu)*
- *Pro zapouzdření multicast a broadcast protokolů (OSPF...)*
- Termíny
	- Passenger protocol — Původní paket
	- Carrier Protocol — Protokol který zapouzdřuje původní paket
	- Transport Protocol — Protocol použitý pro forwarding (IPv4, IPv6)
### *DMVPN (Dynamic Multipoint VPN)*
- *Cisco proprietární pro vytvoření více VPN v dynamické a škálovatelné formě*
- *Hub-and-spoke použit pro vytvoření full mesh*
- *Jednotlivé rotuery mají mGRE (Multipoint GRE)*
# IPsec
- IETF standard
- Definuje, jak VPN zajišťuje přístup mezi IP sítěmi
- Dokáže chránit 4 až 7 vrstvu
- Základní bezpečnostní funkce
	- Důvěrnost
	- Integrita
	- Ověření původu
	- Diffie-Hellman
- Není vázán na specifické nástroje (je flexibilní)
## Bezpečnostní Funkce
- Kombinací technologií se vytváří IPsec Security Association (SA)
- IPsec protokol — Výběr ovlivňuje další dostupné funkce
	- AH (Authentication Header)
		- Pouze pokud není potřebná důvěrnost
		- Podporuje pouze ověření a integritu
	- ESP (Encapsulation Security Protocol)
		- Podporuje důvěrnost a ověření
		- Šifruje IP paket
	- ESP+AH
		- Běžně se nepoužívá kvůli problémům s NAT
- Důvěrnost
	- *DES, 3DES*, **AES, SEAL (proudová šifra)**
	- Způsob šifrování L3 paketu
	- Bezpečnost závisí na použitém algoritmu a velikost klíče
- Integrita
	- *MD5*, SHA
	- Zajišťuje, že data nebyla změněna během přenosu
	- Protokol HMAC (Hashed Message Authentication Code)
		- Sdílené heslo (součást hashe pro integritu)
	- Cisco doporučuje alespoň SHA-256
- Autentizace
	- PSK (Preshared Key)
	- RSA
		- Zašifrován hash identity a klíče (signature)
		- Využíván pro digitální podpisy pro autentizaci
- Diffie-Hellman
	- Asymetrický matematický algoritmus, který umožňuje dvěma počítačům vytvořit sdílený klíš aniž by si ho museli přímo vyměnit
	- Bezpečnost založena na velkých číslech
	- Existují různé skupiny DH pro zjištění síly klíče používaného při procesu
		- Vyšší číslo lepší
		- DH 14, 15 a 16 doporučeny používat do roku 2030
		- DH 19, 20, 21 a 24 používají ECC
	- Fungování
		- Používá se operace modulo s vysokými exponenciálními čísly
		- Oba počítače si vyberou základ ($b$) a číslo, kterým budou modulovat ($m$)
			- Nasdílí si
		- Oba počítače si vymyslí vlastní tajný klíč (dejme tomu, že $x$ a $y$)
			- Počítač A:
				- $b^x\mod{m}=X$ (pošle výsledek B)
			- Počítač B:
				- $b^y\mod{m}=Y$ (pošle výsledek A)
				- Přijme výsledek $X$ od A
				- $X^y\mod{m}$ -> společný tajný klíč L
			- Počítač A:
				- $Y^x\mod{m}$ -> společný tajný klíč L
## IPsec Virtual Tunnel Interface
- Rozhraní na VPN Gateway, které má přidělenou IP adresu a je v routing table
- Zjednodušení konfigurace pro podporu více poboček a vzdáleného přístupu
- Aplikace na virtuální rozhraní
- Dokáže odesílat i přijímat unicast i multicast (směrovací protokoly většinou vyžadují GRE)
- Konfigurované mezi pobočkami nebo jako Hub-and-Spoke