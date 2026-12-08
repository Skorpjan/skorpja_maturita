#maturita 
#HS 
#school 
#networks 
# Standardy a Technologie Sítí WAN
- sítě WAN – definice, účel, topologie a vlastnosti,
- základní pojmy a zařízení používaná v sítích WAN,
- přehled a základní charakteristika technologií sítí WAN.
# WAN
- Geograficky rozlehlá (mezi městy, státy, kontinenty)
- Propojení mezi sítěmi
- Poskytovaná jako služba
	- Většinou vlastní poskytovatel
	- Většinou pro zákazníka nižší bandwidth než v LAN
## Typy
- Private
	- Pouze pro jednoho zákazníka
	- Pevně stanovené provozní standardy (rychlost, zabezpečení, uptime)
		- SLA (Service Level Agreement)
- Public
	- Určeno běžné veřejnosti
	- Dle zákona (u nás) nám musí poskytovatel dát alespoň 60 % domluvené rychlosti
## Účel
- Propojení vzdálených poboček, hostitelů...
- Přístup k internetu a internetovým službám
## Topologie
- Logické — ne fyzické
### Point-to-Point (PtP)
- Jednoduché propojení
- Není redundance
- Běžné pro private WAN a dedikované linky
### Hub-and-Spoke
- Centrální uzel (hub), přes který musí procházet všechna komunikace
- SPoF, snadná správa
#### Dual-Homed
- Hub-and-spoke se dvěma hubs, které jsou navzájem propojené
### Fully Meshed
- Vše nezávisle propojeno se vším
	- PtP mezi vším
- Nejvíce redundantní, nejdražší
#### Partially Meshed
- Propojujeme uzly podle důležitosti
## Vlastnosti
- Nižší rychlosti než LAN, vyšší latence (desítky až stovky ms)
- Často si pronajímáme infrastrukturu nebo je poskytována jako služba
- Vyšší cena za přenos dat
- Nutnost řešení QoS
### Připojení Zákazníka
- Single carrier connection (single-homed)
	- Jeden poskytovatel
- Dual carrier connection (dual-homed)
	- Dva na sobě nezávislí poskytovatelé (redundance)
### *Standardy ve WAN*
- *ISO, IEEE, TIA/EIA*
# Základní Pojmy a Zařízení
## Pojmy
- Customer Premises Equipment (CPE)
	- Zařízení na straně zákazníka (router, modem...)
- Data Circuit-terminating Equipment (DCE)
	- Zařízení ISP, které ukončuje naši fyzickou linku (modem)
- Data Terminal Equipment (DTE)
	- Poskytuje připojení k ISP (router)
- Demarcation Point
	- Hranice zodpovědnosti
- Point-of-Presence (POP)
	- Bod připojení zákazníka k síti ISP
- Local Loop (poslední míle)
	- Připojení k nejbližší ústředně ISP
- Central Office (CO)
	- Ústředna poskytovatele, která nás připojí do sítě ISP
- Toll Network
	- Veškerá infrastruktura ISP
- Backhaul network
	- Spojuje několik přístupových uzlů v síti ISP
- Backbone network
	- Spojuje sítě ISP a vytváří redundantní síť
## Zařízení
- Modem
	- Překlad signálů na jiné médium
	1) Voiceband — Telefonní připojení pomocí zvuku
	2) DSL — Připojení pomocí telefonní linky
	3) Cable — Připojení pomocí Coaxu
- Bezdrátový router — Připojení pomocí mobilního připojení
- Optický adaptér — "Modem" ale pro optiku
- CSU/DSU
	- Podobné modemu
		- Používá se na takové ty věci jako T1, T3...
	- CSU — Ukončení digitálního signálu + error correction a monitoring
	- DSU — Převod linkových rámců na LAN rámce
- WAN core zařízení
	- Specifická zařízení na straně ISP a WAN backbone
	- Speciální routery a L3 WAN switche s podporou extra funkcí
# Technologie a Protokoly
## Starší
### Dedicated
- Pronajatá linka (Leased Line)
	- Dedikované PtP spojení
	- T-carrier (Amerika)
		- T1 — Až 1.544 Mbps
		- T3 — Až 43.7 Mbps
	- E-carrier (Evropa)
		- E1 — Až 2.048 Mbps
		- E3 — Až 34.368 Mbps
	- Drahé, spolehlivé, neškálovatelné a neflexibilní...
### Circuit Switched
- Dial-up (PSTN) — Zvukové pomocí telefonu
- ISDN — Digitální přenos po telefonních linkách
	- Umožňuje PSTN přenášet digitál
### Packet Switched
- Frame Relay
	- Virtuální okruhy pro efektivnější směrování paketů
	- PVC — Permanent Virtual Circuit
		- Propojuje router k více sítím
	- SVC — Switched Virtual Circuit
	- Multiaccess WAN technologie
- ATM — Asynchronous Transfer Mode
	- Přenos dat v malých buňkách (53 bajtů)
	- Užití pro hlas a video (spousta menší dat)
		- Horší pro digitální data
## Moderní
- MPLS — Multiprotocol Label Switching
	- Směrování pomocí tagů (labelů)
	- Traffic engineering, QoS, VPN služby
	- Standard pro enterprise WAN
	- *Máme různé routery (CE — Customer Edge a PE — Provider Edge a P — Internal Provider)*
		- *CE -> PE -(přidá label)-> P(s...) -> PE -(odebere label)-> CE*
- Metro Ethernet (Ethernet WAN)
	- Ethernet v metropolitních sítích
	- Jednoduché, škálovatelné, levné
	- *Virtuální Private LAN Service (VPLS)*
	- *Ethernet over MPLS (EoMPLS)*
### Wired
- DSL (Digital Subscriber Line) — Digitální připojení pomocí telefonu
	- Bandwidth se dělí na POTS (Plain Old Telephone System), Downstream a Upstream
	- ADSL — Asymetrické
		- Downstream > Upstream
	- SDSL — Symetrické
		- Downstream = Upstream
	- Připojení
		- DSLAM
			- Připojuje zákazníky
			- V CO
		- Router -> DSL Modem -> DSLAM -> (PSTN/Internet)
	- DSL & PPP
		- PtP Protokol
		- Protokol mezi prvkem a poskytovatelem — Autentizace zákazníka, přiřazení IPv4, Link quality management
		- Možnosti:
			- Host to network
			- Router to network
		- Mezi routerem a modemem se přenáší PPPoE, od modemu jde PPP s IP uvnitř
- Kabel (DOCSIS) — Přes kabelovou TV infrastrukturu
	- HFC — Hybrid Fiber-coaxial
		- Poskytovatel používá optiku, ale k nám jde jen coax
		- *Router->cable modem-(coax)->optical node-(of)->CMTS*
			- *CMTS — Cable Modem Terminating Systém*
- Optika
	- Páteřní vysokokapacitní sítě
	1) SONET/SDH — Synchronní a pomalé
	2) DWDM — Vylepšení s multiplexací na jednom vláknu pomocí různých vlnových délek
	3) Dark Fiber — Neosvícené vlákno
		- Zavedená optika, která se ještě nepoužívá
	- Zavedení
		1) FTTH (Home)
		2) FTTB (Building)
		3) FTTN (Neighborhood/Node)
### Wireless
- Municipal Wi-Fi
	- Wi-Fi kterou vede obec
		- Někdy pro všechny (za nižší či žádný poplatek) nebo pro zaměstnance města
- Mobilní sítě
	- 3G, 4G, LTE, 5G
	- Router má SIM
- Satelitní (př. Starlink)
- WiMAX
	- Silnější Wi-Fi
	- WiMAX věže
	- Až 50 km
	- IEEE 802.16
	- Pomalejší než LTE
## VPN
- Místo dedikovaných linek
- Bezpečnost, levné, flexibilní (škálovatelné)
- Implementace
	- Site-to-site (VPN na routerech)
	- Remote Access (klient VPN)
## *SD-WAN (Software Defined WAN)*
- *Moderní způsob řízení cesty dat*
- *Centralizace správy více WAN spojů (MPLS + internet)*
- *Výběr cesty dle aplikace*
- *Šetření drahých spojů a posílání packetů levnějšími ale pomalejšími cestami*
- *Rychlé škálování*