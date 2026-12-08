#maturita 
#HS 
#school 
#networks 
# Protokol STP a EtherChannel
- pojem redundantní síť a možné problémy v ní,
- koncepce a použití STP, druhy STP protokolů,
- EtherChannel – popis a využití.
# Redundantní Sít a Možné Problémy
- Redundance je důležitou součástí hierarchického návrhu sítí (a návrhu sítí obecně)
	- Zabraňuje SPoF
	- Součástí je fyzická i logická redundance
## Vznik Smyček
- Na 3. vrstvě ISO OSI modelu smyčky nevadí, protože mají pakety TTL (hop limit) v hlavičce IP paketu
	- Slouží k eliminaci paketů, které by se v síti zacyklily
	- Při každém skoku na další router se sníží o jedna (když dosáhne nuly, tak je zahozen)
- Když dojde ke vzniku smyčky na L2, může dojít k zahlcení sítě
	- Broadcast, multicast nebo unicast rámce při floodingu jsou odesílány všemy egress porty na switchi (kromě přijímajícího)
	- Může dojít k postupnému přetížení sítě tím, že se budou rámce postupně klonovat
# Koncepce a Použití STP
## Vlastnosti
- Generuje bez smyčkovou topologii (na logické úrovni)
	- Zakazuje komunikaci na určitých spojích
	- Umožňuje redundanci na L2
	- Založen na Spanning Tree Algoritmu
- Prvky v STP doméně si vyměňují BPDU rámce (Bridge PDU)
- Prvky jsou bridge (síťové mosty)
	- Fyzickým prvkem je typicky switch
## Bridge ID (BID)
- Struktura
	- 4 bity — Priorita
	- 12 bitů — Extended System ID
		- Číslo VLAN
		- STP může mít pro různé VLAN různé logické topologie
	- 48 bitů — MAC Adresa
		- Základní MAC adresu switche
- Bridge Priority a Extended System ID se zapisují jako 16 bitové číslo, pak tečka a MAC adresa
## Proces
1) Výběr Root bridge — Referenční bod sítě
	- Ideálně by měl být zvolen switch vhodný pro to, aby z něj vedly ostatní větve
	- Volí se podle nejnižšího BID
		1) Ručně nastavená priorita
		2) Nejnižší MAC adresa
		- Extended System ID by mělo být pro celou topologii stejné
2) Výběr Root portů — Cesta k Rood bridge
	- Porty, které algoritmus vyhodnotil jako nejlepší pro odesílání dat směrem k Root Bridge
	1) Volí se na základě path cost (určena rychlostí linky)
		- Root path cost je v rámci součtem path costs od odesílajícího switche k Root bridge
	2) Jestliže má více portů identickou path cost, vybere se ten s nejnižším BID souseda
	3) S nižším Bridge port priority souseda
		- V případě, že jsou BID souseda stejné, obě linky vedou do stejného switche
		- *Port má prioritu 0 až 240 s krokem 16 (výchozí 128)*
		- *Součástí priority je číslo portu (odděluje se tečkou) — 128.1, 128.2...*
3) Výběr Designated portů — Porty, které smí přijímat data
	- Porty, které mohou přijímat data
		- Každý port naproti Root portu (+všechny porty na root bridge)
	- Všechny porty s koncovými hostiteli
	- Pokud máme port, který nemá koncového hostitele a není naproti Root portu, rozhoduje se podle
		1) Nejnižšího BID switche
		2) Nižší Bridge port priority
4) Výběr Alternate portů — Porty, které nejsou v Blocked stavu a slouží jako alternativa při výpadku Root portu
	- Propouští pouze BPDU rámce
	- Jedná se o zbylé porty
## Komunikace v STP
### BPDU Rámec
- 2 druhy
	- Configuration
	- TCN
		- Pouze protocol identifier, version, type
		- Při změně topologie
- Struktura
	- Protocol identifier, version, type
	- Root identifier — BID of the current root bridge
	- Root path cost — Accumulated path cost from a port to the root bridge
	- Bridge identifier — BID of the bridge that sends the BPDU
	- Port identifier — ID of the port that sends the BPDU
### Proces Komunikace
- Každý bridge rozesílá config rámce sousedům
	- Ve výchozím nastavení je každý bridge sám sobě root bridgem
	- Soused přijme rámec a porovná ho s konfigurací
		- Aktualizuje, kdo je root bridge
		- Aktualizuje Bridge ID a root path cost v BPDU rámci
		- Přepošle rámec dál
## Timery
- Kvůli nim je doporučeno mít maximálně 7 switchů v síti
- Hello
	- Interval pro odesílání BPDU rámců (detekce, zda soused existuje a že posílá aktualizované informace)
	- Defaultně 2 s
	- 1 až 10 s
- Forward Delay
	- Čas, který stráví v listening a learning stavu
	- Defaultně 15 s
	- 4 až 30 s
- Max Age
	- Čas, který switch čeká, než se rozhodne změnit logickou topologii sítě
	- Defaultně 20 s
	- 6 až 40 s
## Stavy Portů
- Blocking
	- Port nezískal BPDU
	- Doba podle Max Age
- Listening
	- Přijímá BPDU
	- Zjišťuje, informace o Root Bridge a vysílá BPDU
	- Informuje o změně topologie
- Learning
	- Přijímá a zpracovává BPDU, začíná plnit MAC, forwarduje BPDU ostatních
		- Už zná svou roli
- Forwarding
	- Součástí aktivní topologie
	- Předává provoz hostitelů a přijímá BPDU
- Disabled — Vypnutý
## PortFast
- Edge porty by neměly být součástí STP topologie
- Je-li nakonfigurován, přeskočí se Listening a Learning stav
	- Kvůli timeoutu DHCP
## BPDU Guard
- Switch by neměl obdržet BPDU na portfast
	- Přepne do error-disabled stavu
		- `shut` a `no shut` pro zapnutí
## Zranitelnosti
### Rogue Bridge
- Útočník se může vydávat za root bridge
	- V určitých topologiích může zachytávat většinu provozu v síti
- Obranou je BPDU Guard a Root Guard
	- Root Guard — zaručí, že určitý switch bude root bridgem
	- Pokud switch přijme BPDU s nižším BID, přepne porty do root inconsitent a nebude forwardovat data koncových hostitelů
# Druhy STP Protokolů
- STP IEEE 802.1D-1990 (Původní)
- **STP IEEE 802.1D**-1998 (Common Spanning Tree — základ)
- **PVST+**
	- Per-VLAN Spanning Tree
	- Cisco proprietární
	- PortFast, UplinkFast, BackboneFast, BPDU Guard, BPDU filter, Root Guard, loop guard
- **RSTP** IEEE 802.1w-2001
	- Rapid Spanning Tree Protocol
	- Rychlejší konvergence
	- Zpětně kompatibilní s IEEE 802.1D-1998
- 802.1D-2004 (Převzatí RSTP)
- **Rapid PVST+**
	- Cisco Rapid Per-VLAN Spanning Tree
- **MSTP**
	- Multiple Spanning Tree Protocol
	- Jedna instance spravuje více logických topologií
	- Jedna logická topologie obsahuje více VLAN
	- Původně 802.1s dodatek do 802.1Q, nyní součástí 802.1Q-2005
- **MST**
	- Cisco MSTP
	- Celkem 16 instancí
## RSTP
- Vyšší rychlost při změnách v síti
- Stavy Disabled, Blocking a Listening -> sloučeny do Discarding
- Má stavy
	- Discarding
	- Learning
	- Forwarding
- Blocked ze STP Port může být Backup Port nebo Alternate Port
	- Alternate je alternativní cesta k Root Bridge (okamžitá konvergence)
	- Backup je záložní cesta do stejné kolizní domény (hub...)
		- Nemá okamžitou konvergenci
# EtherChannel
- Původně cisco technologie, která umožňovala spojit více linek do jedné logické
- Otevřený standard vznikle pod 802.3ad a přešel pod 802.1ax (aby jej šlo využít i mimo ethernet — obecně v linkové vrstvě)
- *Existují L2 i L3 technologie pro agregaci*
## Agregace Portů
- Redundantní linky v STP nelze využít k load balancingu
	- STP jednu z nich blokuje
- Lze rovnoměrně rozložit provoz
## Funkce
- Agregace do logické linky
- Konfigurovatelný load balancing
## Výhody
- Konfiguraci stačí provést na jednom virtuálním rozhraní
- Lze využít existující linky
- Dochází k load balancingu
- Na agregované linky STP nahlíží jako na jednu linku
- Při ztrátě jedné z linek není třeba přepočítávat STP
## Protokoly
### PAgP (Port Aggregation Protocol)
- Cisco
- `auto`, `desirable` (`on` — Statické nastavení)
- Pro funkčnost je třeba mít
	- `on` na `on` — Nepoužívá se PAgP
	- Nebo `desirable` na `desirable`, `auto` na `desirable`
### LACP (Link Aggregation Control Protocol)
- IEEE
- `passive`, `active` (`on` — Statické nastavení)
- Pro funkčnost je třeba mít
	- `on` na `on` — Nepoužívá se LACP
	- Nebo `active` na `active`, `passive` na `active`
## Load Balancing
- Max 8 linek
- Součet vah je 8
## Výběr Portu pro Zasílání Dat
- Podle například {source, destination, source a destination}(IP, MAC, port, IP+port)
- Pokud by rámec s MAC A šel nejdřív portem 1 a pak portem 2, bude se zbytečně měnit MAC tabulka
- Forwardovat rámce pomocí Cut-through jednou linkou je rychlejší než provádět switching/flooding i na druhé
- Cílem je simulovat circuit-switched sítě (rychlost)
- LACP používá BID
	- Zvolí se master switch podle nejnižšího BID
		- Volí, které porty budou v port-channelu a jaké ne
		- Porty mají z STP Port ID (priorita + číslo portu)
## Podmínky Funkčnosti
- Je potřeba na obou stranách využít stejný protokol
	- +Kompatibilní nastavení
- Musí se jednat o switchporty
- Všechny port musí mít
	- Stejný standard fyzické vrstvy
	- Stejnou rychlost a duplex
	- Stejné nastavení režimu access/trunk