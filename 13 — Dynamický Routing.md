#maturita 
#HS 
#networks 
#school 
# Dynamický Routing
- charakteristika dynamických routovacích protokolů
- OSPF – druhy, vlastnosti a možnosti nasazení
- OSPF pakety, komunikace, databáze
- OSPF konfigurace.
# Charakteristika Dynamických Routovacích Protokolů
- Dynamické routovací protokoly konfigurují routing v sítích za nás
- Dynamické routovací protokoly jsou schopné reagovat na změny v síti a přizpůsobit tak routovací tabulky jednotlivých routerů
	- Konvergence
## Typy Dynamických Routovacích Protokolů
### Distance-vector
- Routery si sdílí informace o sítích pouze se svými sousedy
- Vytváří routy pouze podle informací od sousedů
- Například
	- RIP — Routing Information Protocol
		- Metrikou je počet skoků
	- EIGRP — Enhanced Interior Gateway Routing Protocol
		- Někdy nazýván hybridním (kombinuje znaky distance-vector a link-state protokolů)
		- Data sdílí jen se svými sousedy
### Link-state
- Drží si v paměti graf větší části sítě
- Například
	- OSPF — Open Shortest Path First
		- Metrikou je celková propustnost routy
- "Link" je segment sítě, který propojuje dva routery nebo koncovou síť připojenou jen k jednomu routeru
- Informace o linku se nazývá "link-state"
## EGP & IGP
### EGP
- Exterior Gateway Protocol
- Využíván mezi routovacími doménamy
- Příklady: BGP (Border Gateway Protocol)
### IGP
- Interior Gateway Protocol
- Typ dynamického routovacího protokolu, který funguje v rámci routovací domény
	- Část sítě, kterou spravuje jedna autorita pomocí jednoho routovacího protokolu (uzavřený autonomní systém)
- Příklady: OSPF, EIGRP, RIP...
# OSPF — Druhy, Vlastnosti a Možnosti Nasazení
## Druhy
- Původní OSPF se dnes již nepoužívá a místo toho se většinou mluví o OSPFv2 nebo OSPFv3
- OSPFv2 — využívá se v IPv4 sítích
- OSPFv3 — využívá se v IPv6 sítích
	- Využívá IPv6 místo IPv4
	- Využívá separátní proces (nesdílí jej s OSPFv2)
## Vlastnosti
### Link-state
- Link-state nám udává vlastnosti linku
	- V OSPF nás zajímá bandwidth, zda je up nebo down...
1) Router si najde sousedy
2) Routery si vymění LSAs (Link-state Advertisments)
	- Obsahují informace o jednotlivých záznamech v LSDB
3) Routery si vytvoří LSDB (Link-state Database)
4) Routery spustí SPF algoritmus
5) Routery najdou nejlepší routy do jednotlivých cílů
	- Routy se zapíší do směrovací tabulky
### Komponenty
- Využívá vlastních zpráv 
	- Využívány k výměně informací o síti a její topologii
- Datové struktury
	- Má vlastní databáze na routeru a v nich tabulky
- Dijkastra SPF algoritmus
	- Kumulativní výhodnost/nevýhodnost cesty
	- Vytváří SPF strom tak, že každý router posadí do kořene stromu a následně spočítá nejkratší cestu ke každému dalšímu uzlu z daného routeru
### Metrika
- Metrika se v OSPF počítá pomocí vzorečku `reference-bandwidth / interface-bandwidth`
	- Pokud by měl výsledek vyjít jako menší než 1, je výsledkem 1
## Možnosti Nasazení
- OSPF má podporu více `areas`
	- `area` označuje námi zvolenou část naší sítě, v níž OSPF pracuje částečně samostatně
	- Jedná se o routing doménu OSPF
	- LSA typů 1 a 2 se šíří jen v dané `area`
		- Snižuje celkový OSPF provoz
	- Logicky rozděluje topologii
	- Označují se 32-bitovým číslem
	- `areas` jsou hierarchické
		- `area 0` je určena pro páteřní síť, která propojuje naše zbylé routing domény
		- Všechny `areas` jiné než `0` musí být propojeny s `area 0`
		- Umožňuje nám mít menší routing tabulky
		- Nižší link-state overhead
### Single Area
- Všechny routery se nachází v jedné `area`
- Měla by se používat `area 0`
### Multi-area
- Routery jsou v různých `areas`
- Routery spojující více `areas` se nazývají Area Border Routers (ABRs)
- Podporuje hierarchický routing
	- Routing probíhá i mezi jednotlivými `areas`
		- `interarea routing`
	- Spousta náročných operací (přepočítávání cest...) zůstává v jedné routing doméně
- Nové informace o topologii sítě dostanou všechny routery napříč všemi doménami, akorát na jejich základě nemusí všechny routery provádět SPF algoritmus a akorát jim může stačit upravit routing tabulku
# OSPF Pakety, Databáze, Komunikace
## Pakety
- Pět typů paketů
	- Hello packet
		- Oznamuje, že je daný router (stále) naživu
		- Vytváří nová sousedství
		- Obnovuje dead-timer u ostatních routerů
		- Verze, Rotuer ID, Area ID, authentication, network mask, hello interval, dead interval, priorita, DR a BDR, list sousedů...
	- Database description (DBD) packet
		- Celkové shrnutí všech záznamů v LSDB (Link-state Database) tabulce
		- Posílá se v exchange stavu a pak každých 30 minut ve full stavu
	- Link-state request (LSR) packet
		- Dotazujeme se na další informace o některých zápisech v LSDB
		- Loading stav
	- Link-state update (LSU) packet
		- Odpověď na LSR
		- Loading stav
	- Link-state acknowledgement (LSAck) packet
		- Odpověď na packety — acknowledgement, že jsme je dostali
## Databáze
- Adjacency Database
	- Neighbour tabulka
	- Seznam všech sousedů routeru
	- Odlišné pro všechny routery
- LSDB (Link-state Database)
	- Topology tabulka
	- Reprezentuje informace o všech routerech v síti a lincích mezi nimi
- Forwarding Database
	- Routing tabulka
## Komunikace
- Komunikace se liší podle toho, zda jsme na multiaccess nebo point-to-point linku
- Na point-to-point si routery informace vyměňují napřímo pomocí multicast IP adresy `224.0.0.5`
- Na multiaccess síti si routery informace vyměňují pomocí DR (Designated Routeru) a BDR (Backup Designated Routeru)
	- Nové informace se nejdříve posílají na DR a BDR pomocí multicast IP adresy `224.0.0.6`
		- Vždy je jen jeden DR a jeden BDR v jedné multiaccess síti, tedy jich je v routovací doméně tolik, jako máme multiaccess sítí v daném routovací doméně
		- DR se vybírají podle priority (vyšší lepší — 0 znamená, že se nikdy nestane DR ani BDR) a následně router ID. Pokud se do sítě připojí router s vyšší prioritou a vyšším router ID, stane se DR až po výpadku aktuálního DR a BDR
			- Po výpadku aktuálního DR se automaticky novým DR stává aktuální BDR
	- DR následně pakety přeposílá pomocí multicast IP adresy `224.0.0.5` všem ostatním routerům
	- Multiacccess síť je taková síť, kde má více routerů přístup ke stejnému linkovému segmentu
### Stavy

| Stav           | Popis                                                                                                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Down State     | - Zatím router nezískal žádné hello pakety<br>- Router posílá hello pakety<br>- Přechází do Init stavu                                                                            |
| Init State     | - Hello pakety získány od souseda<br>- Přechází do Two-Way stavu                                                                                                                  |
| Two-Way State  | - Komunikace mezi routery je obousměrná<br>- Na multiaccess linkcíh, routery vybírají DR a BDR<br>- Přechází do ExStart stavu                                                     |
| ExStart State  | - Na ptp sítích, si oba routery vyberou, který z nich začne výměnu DBD paketů a vybere prvotní sekvenční číslo DBD paketu                                                         |
| Exchange State | - Routery si vymění DBD pakety<br>- Pokud router potřebuje další informace, přechází se do Loading stavu, jinak se přechází do Full stavu                                         |
| Loading State  | - LSRs a LSUs jsou využity k tomu, aby se routery dozvěděly dodatečné informace o jednotlivých lincích<br>- Routy jsou vypočteny pomocí SPF algoritmu<br>- Přechází do Full stavu |
| Full State     | - LSDB routeru je synchronizovaná                                                                                                                                                 |

# Konfigurace
- `router ospf <pid>`
## Konfigurace Router ID
1) Pokud je router ID nakonfigurováno explicitně, použije se dané router ID
2) Pokud není nakonfigurováno explicitně, ale je nakonfigurován loopback, použije se nejvyšší IPv4 adresa některého loopback interface
3) Pokud není nakonfigurován ani loopback, použije se nejvyšší IPv4 adresa aktivního IPv4 rozhraní
## Konfigurace Pasivních Rozhraní
- Pasivní rozhraní je takové rozhraní, na kterém nepřijímáme hello packety (a ani je neposíláme)
	- Sníží zátěž na daný linkový segment (neposílá do sítě hello packety)
	- Útočníci nebudou moct využít navázání sousedství k tomu, aby ovlivnili tvorbu rout v síti
- Nekonfiguruje se na rozhraních mezi více OSPF-enabled routery
## Konfigurace Multiaccess a Point-to-Point
- Konfiguruje se na rozhraní
- Konfigurace point-to-point není nutná, point-to-point síť bude fungovat i v multiaccess režimu
	- Nebude ale tak efektivní
## Konfigurace Intervalů
- Lze nakonfigurovat hello a dead intervaly
	- Hello interval — jak často posíláme hello pakety
	- Dead interval — jak dlouho čekáme na další hello paket, než se rozhodneme změnit topologii
## Konfigurace `reference bandwidth`
- Je dobré nakonfigurovat, protože bychom jinak nebyli schopni rozeznat rozdíl mezi fast-ethernetem, gigabit ethernetem a rychlejšími...
- Lze také manuálně nastavit cost na jednotlivých rozhraních
	- Může být využito k tomu, aby byl jeden link používán pro směrování paketů tam, a druhý pro směrování paketů zpátky
## Konfigurace Loopbacku
- Pokud chceme, aby byl loopback na cisco routerech považován za síť a ne za hostitele, je třeba jej nastavit na point-to-point
## Konfigurace Pomocí `network`
- Příkaz, který routeru říká, které sítě má propagovat
	- Využívá wild-card
		- Wild-carda je opak masky podsítě
### Propagace Default Routy
- OSPF router může propagovat default routu ostatním routerům