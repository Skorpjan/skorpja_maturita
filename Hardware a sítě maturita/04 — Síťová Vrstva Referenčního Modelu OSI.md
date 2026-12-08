#maturita 
#HS 
#school 
#networks 
# Síťová Vrstva Referenčního Modelu OSI
- účel, funkce síťové vrstvy,
- protokoly síťové vrstvy a jejich datové jednotky,
- princip paketového přenosu dat.
# Účel
- Výměna dat mezi hostiteli napříč vzdálenými sítěmi
	- Funguje ale i v místní síti
# Funkce
- Logická adresace koncových uzlů v síti (subnetace)
- Zapouzdření datových jednotek 4. vrstvy
- Předání paketu spojové vrstvě k odeslání
- Směrování paketů mezi sítěmi
- Fragmentace a sestavení paketů
- NAT
- QoS
- IPsec (šifrování)
- *ACL — Filtrace paketů*
# Prvky
- Router (směrovač)
	- Má procesor, OS, RAM, trvalou paměť (Flash, NVRAM)
	- Alespoň dvě síťová rozhraní (nemusí být fyzická)
	- Plní si svou routovací tabulku
		- Obsahuje záznamy o cestách do jiných sítí
		- Router může mít více cest do stejného cíle (vybírá tu nejvýhodnější)
# Protokoly a Datové Jednotky
## IP
### Vlastnosti Protokolu
- Bezestavový
	- Není vytvářeno spojení před odesláním paketu
	- Řeší jiné protokoly vyšších vrstev
- Bez záruky doručení — Best Effort
	- Nemá prostředky pro zajištění doručení
- Nezávislý na médiu
- Datovou jednotkou je paket
### IPv4
- Nejrozšířenější síťový protokol
- Adresy o délce 32 bitů
	- Zápis: 4 oktety v desítkové soustavě oddělené tečkou
	- Dělí se na síťovou (prefix) a hostitelskou část
		- Prefix je dán délkou prefixu (CIDR notace) nebo maskou podsítě
		- První adresa = adresa sítě
		- Poslední adresa = broadcast
- Záhlaví paketu obsahuje zájmena
	- Verzi
	- Délku záhlaví
	- Možnosti související s QoS
	- Délka paketu
	- Identifikace
	- TTL
		- Ochrana před vznikem smyček
		- Hodnota se snižuje s každým skokem na další router
		- Dosáhne-li nuly, paket se zahodí
		- Windows: 128, Linux často 64 nebo 255
	- Přenášený protokol
	- Kontrolní součet hlavičky
	- Adresa zdroje a cíle
- Nevýhody
	- Vyčerpání adresního prostoru
	- Nárůst objemu směrovacích pravidel
	- Chybí přímá konektivita koncových bodů — NAT
### IPv6
- Adresy o délce 128 bitů
	- Podsítě přidělovány po 64 bitových blocích
	- Zápis — 8 hextetů v hexadecimální soustavě
		- Odděleny dvojtečkou
		- Dvě dvojtečky zastupují nejdelší rozsah samých nul
- Vznik
	- Nedostatek IPv4 adres
	- Absence end-to-end konektivity
- Rozsáhlejší a souvislejší adresní prostor
- Jednodušší směrování paketů
- Odpadá nutnost překladu adres — Jedna adresa pro každé zařízení v internetu
- Záhlaví
	- Méně polí než v IPv4, ale delší
	- Místo TTL má Hop Limit
	- Může mít více záhlaví IPv6 (pokud Next Header obsahuje IPv6)
- Pole
	- Version
	- *Traffic Class*
	- *Flow Label*
	- *Payload Length*
	- Next Header
	- Hop Limit
	- Zdrojová a Cílová adresa
- Místo ARP používá NDP (Neighbor Discovery Protocol)
	- Součástí ICMPv6
### Koexistence IPv4 a IPv6
- Dual Stack
	- Uzly podporují oba protokoly zároveň
	- Mají adresy obou protokolů
- Tunneling
	- Přenos IPv6 paketů prostřednictvím sítě IPv4 (podobně jako VPN)
- Translation
	- IPv6 je překládán na IPv4 a zpět
## ICMP (Internet Control Message Protocol)
- Poskytuje zpětnou vazbu o problémech v síti
- Zprávy nemusí být zpracovány povinně
	- Často zakázány z důvodu bezpečnosti
		- Mapování sítě...
- Verze pro IPv4 a IPv6
- Funkce
	- Echo request, reply, destination unreachable, service unavailable
	- Time exceeded (TTL), route redirection
### Destination Unreachable
- Pokud přijatý paket nelze doručit
	- Typicky odesílá router
- Oznamuje odesílateli, že cíl není dostupný
	- Podrobnosti udává kód zprávy
- *Některé kódy*
	- *0 — Net unreachable*
	- *1 — Host unreachable*
	- *2 — Protocol unreachable*
	- *3 — Port unreachable*
### Time Exceeded
- Zasílá router, pokud TTL klesne na 0
- Při přechodu paketu se TTL sníží o 1
- Zprávu využívá `traceroute`/`tracert`
	- Záměrně zasílá ICMP zprávy s nízkým TTL
## Směrovací Protokoly
- OSPF (Open Shortest Path First)
- EIGRP
- BGP
- RIP
- Více [[13 — Dynamický Routing|zde]]
# Princip Paketového Přenosu Dat
- Data se dělí do paketů
	- Na jednom spoji se střídají pakety od různých hostitelů — nejedná se o souvislý stream dat mezi dvěma body
	- Packet-switched sítě — Opak k circuit-switched
- Síťový prvek posílá paket zapouzdřený v rámci na router
- Router rámec rozpouzdří, provede inbound ACL, routing paketu, NAT, outbound ACL a zapouzdří ho do dalšího rámce (jiný rámec než předtím)
	- MAC adresy se mění
	- IP adresa se (většinou) nemění (až na NAT)
## Druhy Cílů Paketů
- Hostitel sám o sobě
	- `127.0.0.1`
	- `::1`
- Místní hostitel — Adresát ve stejné síti jako odesílatel
- Vzdálený hostitel — Adresát v jiné síti než odesílatel
## Výchozí Brána
- Síťový uzel schopný směrování paketů
	- Většinou router
- Předává pakety určené uzlům jiných sítí
- Počítače ji využívají k tomu, aby mohli komunikovat do internetu
## Nastavení Adresy
- Staticky
- Dynamicky (DHCP nebo stateful DHCPv6)
- Automaticky (SLAAAC, link-local adresy a APIPA)
## Směrování a Směrovací Tabulka
- Pravidla pro směrování
	- Vyjadřují směr dalšího doručování
		- Cílová adresa a maska jsou selektor pravidla
		- Adresa brány (next hop) a rozhraní slouží pro předání paketu
		- Metrika a Administrative Distance vyjadřují prioritu pravidla
	- `0.0.0.0/0` — Default route (výchozí brána)
		- Pro pakety, pro něž není specifičtější pravidlo