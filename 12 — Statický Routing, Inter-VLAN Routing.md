#maturita
#HS 
#school 
#networks 
# Statický Routing, Inter-VLAN Routing
- princip routingu
- routovací tabulka
- charakteristika, konfigurace a možnosti použití statického routingu
- Inter-VLAN routing, varianty Inter-VLAN routingu
# Princip Routingu
- Prvek, který dělá routing (například router), má takzvanou routovací tabulku
	- Vyžaduje práci na CPU
	- Routing provádí každý prvek, který má NIC a přistupuje k síti
- V routovací tabulce jsou záznamy o sítích (adresa a maska sítě) a k nim přiřazené směry, kterými je má router poslat dál.
	- Next Hop, nebo odchozí interfejs
		- Pokud v záznamu není odchozí interfejs ale next hop, lze exist interfejs zjistit z jiných záznamů v tabulce (router si najde, v jaké síti se next hop nachází a k jakému interfejsu má tuto síť přiřazenou)
- Každý router dělá routing sám za sebe
	- Routery předávají packety dalším routerům (nebo nakonec cílovým hostitelům)
- Při routingu nevznikají (trvalé) smyčky
	- V packetu máme záznam TTL (hop limit), který se snižuje při každém provedení routingu
		- Žádný packet nezůstane v případné smyčce věčně
		- Packet s nulovým TTL se zahazuje
- Packet může mít k cíli více cest
## Proces Routingu
1) Router přijme rámec
2) Router de-encapsuluje rámec a získá packet
3) (provede se inbound ACL)
4) Router provede routing a najde interfejs, kterým by packet měl poslat pryč
	- Pokud není nalezen žádný odpovídající záznam, packet se zahazuje
5) (provede se outbound ACL)
6) Router packet zapouzdří do rámce
7) Router odešle rámec
## Hledání Routy
- O využité routě se rozhoduje následujícím způsobem:
	1) Prochází se routy od nejpřesnější po nejobecnější a vybírá se routa s nejdelším shodným prefixem s adresou, která je v paketu, který chceme směrovat
	2) Vybírá se routa s nejnižší AD (Administrative Distance)
	3) Vybírá se routa s nejnižší metrikou
## Administrative Distance (AD)
- Administrative Distance slouží k porovnávání důvěryhodnosti protokolů
	- Záznamy generované automaticky (L a C) mají AD 0
	- Záznamy generované staticky mají AD 1 nebo vyšší, pokud se jedná o floating routu
	- Záznamy EIGRP mají 90
	- Záznamy OSPF mají 110
	- Záznamy RIP mají 120
## Metrika
- Metrika slouží k porovnání jednotlivých cest od určitého protokolu
	- Každý protokol si řeší sám
## Mechanismy Forwardingu
### Process-switching (Packet-by-Packet)
- Routing se provádí pro každý packet
### Fast-switching
- Routing se provádí jen u prvního packetu, a následně, pokud dostáváme packety se stejným cílem, se packety akorát posílají tím samým směrem
### Cisco Express Forwarding
- Proprietární způsob switchingu packetů, který funguje jako rychlejší alternativa k process-switching a fast-switching
- Využívá FIB tabulku
	- Forwarding Information Base
	- Plní se automaticky (ne dynamicky)
# Směrovací Tabulka
- Uložená v RAM
- Plní se staticky, dynamicky nebo automaticky
## Záznamy
- Ve směrovací tabulce jsou zapsány routy
### Struktura Záznamu
```Router
S 10.0.4.9/24 [1/1] via 10.0.3.2 <route stamp>, Serial 0/1/1
C 10.0.1.0/24 [0/1] is directly connected <route stamp>, GigabitEthernet0/0/0
L 10.0.1.1/32 [0/1] is directly connected <route stamp>, GigabitEthernet0/0/0
```
- Typ záznamu (S,C,L...)
- Adresa sítě (`10.0.4.9`)
- Délka prefixu (`/24`)
- Administrative distance a metrika (`[1/1]`)
- Next hop (`via 10.0.3.2` nebo `is directly connected`)
- Route timestamp (časový záznam)
	- Před jakou dobou byla síť routerem objevena
	- Například `00:00:23`
- Exit interface (`Serial 0/1/1`)
### Typy Záznamů
- L (Local)
	- Lokální interfejs
	- DC (Directly Connected)
	- Pro router (označuje jeho interfejsy)
		- Bez nich by nemohl určit, že si má nějaký paket převzít on sám
	- Délka prefixu `32`
	- AD a metrika: `0/1`
- C (Connected)
	- Připojení linkový segment
	- DC (Directly Connected)
	- AD a metrika: `0/1`
- S (Static)
	- Nastavované námi staticky
	- AD a metrika: `1/1` (většinou — floating routy mají jinou AD)
	- Floating routy
		- Jedná se o statické routy, kterým byla nastavena vyšší administrative distance, aby fungovaly jako záložní routy
			- Například by mohla selhat routa generovaná dynamickým protokolem, ale námi nastavená méně výhodná routa by stále fungovala
		- Místo nich jsou preferované jiné routy (často i routy generované jinými protokoly)
		- Vytváří se stejně jako jiné statické routy, akorát se specifikuje číslo pro Administrative Distance (vyšší než 1)
- S\* (Default)
	- Defaultní routa
	- Využita tehdy, když v routovací tabulce není nalezen specifičtější záznam
		- Svým prefixem odpovídá všem adresám
### Sumarizační Routa
- Lze využít k tomu, abychom si zjednodušili práci (nemuseli zapisovat tolik záznamů) a zároveň práci zjednodušili routeru (nebude muset procházet tolik záznamů)
- Označuje více sítí najednou
	- Místo toho, abychom vytvářeli routu pro `10.0.0.0/24` a `10.0.1.0/24` nám může stačit vytvořit routu pro `10.0.0.0/16`
### Výběr Routy
- Prvním krokem při výběru routy je nalezení odpovídajícího prefixu sítě
	- Zda prefix odpovídá naší adrese zjistíme tak, že vezmeme adresu a masku, která je uvedená v záznamu, a mezi nimi provedeme logický součin (operaci bitový AND)
		- Pokud výsledek odpovídá adrese v záznamu routing tabulky, naše adresa patří do sítě, ke které routa vede
# Charakteristika, Konfigurace a Možnosti Použití Statického Routingu
## Charakteristika
- Statický routing se konfiguruje staticky (ručně)
- Není přizpůsobivý
	- Pokud vypadne statická routa a není přítomná žádná záložní (nebo defaultní) routa, router bude muset packet zahodit
- Nezahlcuje síť dalšími packety (na rozdíl od dynamických protokolů, u kterých spolu prvky musí komunikovat)
## Konfigurace
- V terminálu :D
- Konfiguruje se globálně na routovacím prvku (ne na jednotlivých interfacech)
- Na cisco prvcích příkaz `ip route <adresa> <maska> <next-hop> [Administrative-Distance]`
## Možnosti Použití Statického Routingu
- Statický routing lze využít v menších sítích, kde není příliš záznamů
- Statické záznamy lze využít k přidání záložních cest
- Lze využít pro routy, které chceme, aby se používaly vždy (například routy k firemnímu serveru...)
- Lze využít k definici defaultní routy
# Inter-VLAN Routing, Varianty Inter-VLAN Routingu
- Routing mezi různými VLANy
	- Proces komunikace mezi VLANy
## Typy
### Legacy
- Na jeden router se připojí tolik kabelů jako máme VLAN
	- Routery většinou nemají mnoho portů
	- Není dobře škálovatelné
	- Dnes se příliš nepoužívá
### Router-on-a-Stick
- Router se připojí na trunk-link switche
	- Nakonfiguruje se podle IEEE 802.1Q
- Na více VLAN se využívá jenom jeden kabel
- Router pracuje s tagovanými rámci
	- Router musí mít podporu VLAN
- Dobré pro menší sítě
- Je třeba nakonfigurovat subinterfacy
	- Logické rozhraní, které je ve vztahu slave vůči fyzickému rozhraní
		- Je třeba, aby bylo fyzické rozhraní zapnuto, aby bylo zapnuté i pod-rozhraní
	- Má stejnou MAC adresu jako fyzické rozhraní, ale vlastní IP adresu
- Na straně switche je třeba nakonfigurovat trunk
### MLS (Multi-Layer Switch)
- L3 switch
	- Multilayer switch, který využívá vrstev:
		- L1 (fyzická)
		- L2 (spojová)
		- L3 (síťová)
	- Podporuje routing
	- Vykonává funkce třetí vrstvy na úrovni HW
	- Hledá odchozí port na základě cílové IP adresy nebo MAC adresy
	- Využívá fast-switching
- IP adresace se konfiguruje na SVI
	- Funguje jako default gateway
	- Implementuje zapozdření v IEEE 802.1Q rámcích
- Rychlejší než RoaS
- Není potřeba žádných dalších spojů
- Lze využít s společně etherchannelem
# Příklad Routing Tabulky
![[Pasted image 20251207133452.png]]
```
C	10.1.1.0/24	ISDC	G0/0
L	10.1.1.1/32	ISDC	G0/0
C	10.1.2.0/24	ISDC	G0/1
L	10.1.2.1/32	ISDC	G0/1
C	209.165.200.224/30	ISDC	S0/0/0
L	209.165.200.225/32	ISDC	S0/0/0
S	192.168.10.0/24	[1/0]	via 209.165.200.226	S0/0/0
S	192.168.11.0/24	[1/0]	via 209.165.200.226	S0/0/0
```
