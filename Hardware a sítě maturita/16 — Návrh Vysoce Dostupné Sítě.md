#HS 
#school 
#maturita 
#networks 
# Návrh vysoce dostupné sítě
- principy hierarchického návrhu sítě,
- redundance na fyzické a linkové vrstvě,
- redundance na síťové vrstvě a WAN.
# Vysoce Dostupná Síť
- Využívá vysoce dostupné protokoly
	- Vysoce dostupné protokoly monitorují stav primárního prvku (HSRP...)
# Principy Hierarchického Návrhu Sítě
## Hierarchická Síť
- Způsob plánování sítě s rozdělením dle funkce
- Počítáme s redundancí, [[#Vysoce Dostupná Síť|vysokou dostupností]] a škálováním
- Dva hierarchické modely
	- Třívrstvý
		1) Access Layer (Přístupová Vrstva)
		2) Distribution Layer (Distribuční Vrstva)
		3) Core Layer (Páteřní Vrstva)
	- Dvouvrstvý
		1) Access Layer (Přístupová Vrstva)
		2) Collapsed Core (Distribution + Core)
### Vrstvy
1) Access
	- Obsahuje koncová zařízení, AP, switche...
	- První bod připojení
	- Řešíme
		- Autentizace (802.1X)
		- Segmentace VLAN
		- Bezpečnost, QoS
		- STP
2) Distribution
	- Využíváme především L3 switche
	- Agregace access bloků
	- Řeší se inter-VLAN routing
	- Operuje na L2 a L3
	- Řešíme
		- Routing (OSPF, Inter-VLAN routing)
		- ACL
		- HSRP
3) Core
	- L3 switche, Routery, to co vyžaduje ISP
	- Poslední agregace distribučních bloků
	- Maximální rychlost a minimální latence
	- Řešíme
		- Routing
		- (QoS, Firewall)
		- připojení k ISP
# Redundance na Fyzické a Linkové Vrstvě
## Fyzická
- Redundantní HW
	- Duální napájení
	- Duální kritická zařízení
- Redundance přenosových médií
	- Fiber a Metalika
## EtherChannel
- Vyšší propustnost
- Load balancing
- Automatický failover
- Redundance kabeláže
![[17 — Protokol STP a EtherChannel#EtherChannel]]
## STP
- Redundance na linkové vrstvě
- Prevence smyček
	- Generuje logickou bezsmyčkovou topologii na druhé vrstvě
- Různé implementace
	- STP
	- RSTP
	- MSTP
	- PVST+
- Náhrady
	- SPB, Trill
![[17 — Protokol STP a EtherChannel#Koncepce a Použití STP]]
# Redundance na Síťové Vrstvě a WAN
## First Hop Redundance
- FHRP
	- Redundance výchozích bran
	- Různé implementace
		- HSRP, GLBP (Cisco)
		- VRRP
### FHRP
- Redundance first hop L3 prvků
- Skupina routerů zastupuje virtuální router
	- Sdílí IP adresu a MAC
- Pouze jeden z routerů je aktivní (forwarding), zatímco ostatní jsou standby
- Konfiguruje se na interfacech, kde má FHRP pracovat
- Routery si pravidelně posílají hello packety
	- Podle hello timeru
	- Dead timer určuje, kdy má dojít k nahrazení routeru
- Nepodporuje loadbalancing, ovšem jeho implementace jej podporovat mohou
### HSRP
- 2 verze
- Cisco proprietární
- Jedna instance na jeden subnet
	- Může mít více instancí
- Election
	- Forwarding router se volí podle priority (vyšší = lepší)
		- Priority 0 až 255 (100 je defaultní)
- Preemption
	- Automaticky se elektuje router s vyšší prioritou
- Stavy
	- Initial
		- Změna konfigurace nebo se aktivuje rozhraní
	- Learn
		- Router nezná adresu virtuálního routeru
		- Cílem je zjistit adresaci
		- Nezískal hello message
	- Listen
		- Router získal informaci o virtuální adrese (například že byla nastavena)
		- Naslouchá hello messages
	- Speak
		- Router periodicky zasílá hello messages
		- Zjišťuje, zda bude forwarding nebo standby
	- Standby
		- Router připraven na nahrazení aktivního routeru
	- Active
		- Forwarding router
## Floating Routy
- Lze nastavit floating routy
	- Jedná se o statické routy s vyšší administrative distance
## Dynamický Routing
- Může nám pomoct s redundancí
- Při výpadku linku se může začít využívat jiná routa do destinace
	- OSPF, EIGRP
## Redundance WAN
- Redundance našeho připojení do internetu
	- Většinou je výpadek internetu chyba ISP (nebo překopnutí kabelu...)
### Multi-Homed Připojení
- Dual-Homed
	- Připojení k jednomu ISP přes dvě linky
	- Redundance a load-balanding
- Multihomed
	- Připojení k více ISP
- Dual-multihomed
	- Připojení k vícě ISP přes dvě linky
- Vše lepší než single-homed