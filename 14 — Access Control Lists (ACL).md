#maturita 
#HS 
#school 
#networks 
# Access Control Lists (ACL)
- účel a charakteristika ACL,
- standardní a rozšířené IPv4 ACL,
- ACL v IPv6.
# Účel a Charakteristika ACL
## Účel
- Filtrace a řízení síťového provozu na základě stanovených pravidel určující dané vlastnosti síťového provozu
	- Protokol, IP adresa zdroje...
- Bezpečnostní funkce
	- Chceme omezit, k jakým službám mají lidé z venku (případně zevnitř) přístup
## Struktura
- ACL se skládají z ACE (Access Control Entries)
	- Sada sekvenční pravidel
		- Vyhodnocovány od prvního k poslednímu
			- Princip "First match" — jakmile se nalezne pravidlo, které provozu odpovídá, aplikuje se
				- Další záznamy už se neřeší
			- Seznam ACL musí mít alespoň jeden `permit` záznam, jinak by bylo zahozeno vše
				- Na konci seznamu je implicitní `deny` aplikovaný na všechen provoz
					- Často chceme dát explicitně, protože se tento implicitní záznam neloguje
- Pravidla mají svá čísla (standard i extended)
	- Při zadávání sekvenčních pravidel číslo nezadáváme
		- Automaticky se volí číslo o 10 větší než poslední, abychom do prostoru mezi pravidly mohli v budoucnu vložit pár dalších
	- Může být nepovinně specifikováno na začátku příkazu
	- ACL mohou být identifikovány buď číslem nebo jménem
- Každé pravidlo (standard i extended) musí obsahovat akci pravidla
	- `permit` — Povolí provoz, pokud jsou podmínky splněny
	- `deny` — Zakáže provoz, pokud jsou podmínky splněny
- K ACL můžeme dát také komentář pomocí `remark`
	- Slouží k dokumentaci
## Umístění ACL
- ACL se aplikuje na samotná rozhraní a to ve dvou režimech
	1) Inbound
		- Řeší se před směrováním (a NATkou)
	2) Outbound
		- Řeší se po směrování
	- `Router(config-if)# ip access-group <ACL> <in|out>`
- Lze aplikovat na virtuální rozhraní VTY (Virtual Teletype)
	- Pokud se nastaví jako `in`, omezujeme, kdo má přístup přes SSH/telnet
	- Pokud se nastaví jako `out`, omezujeme, kam má přístup přes SSH/telnet
	- Využívá se příkazu `access-class`
- Obecně by se ACL měly umisťovat tam, kde mají největší důsledek na efektivitu
	- Nejčastěji matchující pravidla první...
	- Standard ACL dávat co nejblíže k cíli (protože nemůžeme filtrovat podle cíle)
	- Extended ACL dávat co nejblíže ke zdroji (abychom šetřili síť)
## *Editace ACL*
- *Pokud chceme vložit záznam mezi jiné, musíme specifikovat číslo mezi danými záznamy, nebo dané záznamy změnit*
	- *Odstranit lze záznam pomocí `no <number>`*
# Standardní a Extended IPv4 ACL
## Standard
- Pracuje pouze na 3. vrstvě
	- Pracuje se zdrojovou IPv4 adresou
- Označeny čísly z rozsahů: 1–99 a 1300–1999
	- Pokud chceme označit slovy `ip access-list standard <name>`
	- Pokud chceme označit číslem `access-list <number> <pravidlo>`
## Extended
- V číselném zápisu jsou označeny pomocí číselného rozsahu mezi 100–199 a 2000–2699
- Pracuje na 3. a 4. vrstvě
	- Pracuje se zdrojovou IP adresou
	- Pracuje s cílovou IP adresou
	- Pracuje s protokolem
		- Udává se na začátku (`tcp`, `udp`, `icmp`...)
		- `ip` — Jakýkoliv protokol
	- Lze specifikovat porty (source i destination)
		- `any` — Všechny porty
		- `eq` — Specifický port
		- `gt` a `lt` — Větší/menší než
		- `neq` — Všechny porty kromě
		- `range` — Rozmezí
		- Lze specifikovat číslem nebo službou (například www, https, ftp...)
	- U TCP lze využít `established`, který se dívá na to, zda se jedná o návratovou TCP komunikaci
```Router
{deny | permit} <protocol> <source> <wildcard> [operator [port]] <destination> <wildcard> [operator [port]] [established] [log]
```
## Zápis IP Adresy
- Můžeme napsat IP adresu a wildcardu (v podstatě negace masky)
- Můžeme napsat `host` a IP adresu hostitele
- Můžeme napsat `any` — Jakýkoliv hostitel
# ACL v IPv6
- Funguje pouze u extended
- Nepoužívá se zápis pomocí wildcard, ale pomocí délky prefixu
- Příkaz `ipv6 traffic-filter`