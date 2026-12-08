#SW 
#maturita 
# Služby DNS, DHCP
- obecná charakteristika služeb DNS a DHCP
- konfigurace a správa služby DNS v OS Windows a v UNIX-like OS
- konfigurace a správa služby DHCP v OS Windows a v UNIX-like OS.
# Obecná Charakteristika
## DNS (Domain Name System)
- Port 53
- Překlad mezi doménovými názvy a IP adresami
	- Rozdělení zón podle vyhledávání
		- Dopředné vyhledávání (Forward lookup)
			- Překlad doménového názvu na IP
		- Zpětné vyhledávání (Reverse lookup)
			- Překlad IP na doménový název
	- Rozdělení zón podle hierarchie
		- Primární (Master)
			- Read a write funkce
		- Sekundární (Slave)
			- Slouží jako redundantní read only kopie primární zóny
		- Stub (Read only)
			- Menší obdoba sekundární zóny
- DNS je hierarchická databáze
	1) Vrchol je root domain `.`
	2) Top-level domény (`.com`, `.cz`...)
	3) Second-level domén
	4) Subdomény
- Máme záznamy
	- A — IPv4 -> název
	- AAAA — IPv6 -> název
	- NS — Překlad na adresu autoritativního názvového serveru
	- MX — Překlad na adresu nebo název mail serveru
	- CNAME — Překlad na alias pro jiný záznam
	- PTR — Překlad na doménový název (zpětný překlad)
	- TXT — Textové informace používané jinými službami
## DHCP (Dynamic Host Configuration Protocol)
- Porty 67 a 68
- Služba pro dynamické přiřazování IP adresace a jiných parametrů koncovým uzlům
	- Název domény, hostname, Log server, NTP server...
- Adresy můžeme alokovat (rezervovat) dvěma způsoby
	- Staticky
		- Na straně serveru je nakonfigurována MAC adresa, se kterou je propojená konfigurace klienta s danou MAC adresou
	- Dynamicky
- Využívá se, abychom nemuseli konfiguraci klientům přidělovat manuálně, a abychom zároveň měli centralizovanou správu jejich konfigurace
	- Vhodné i pro auditing (víme jakému počítači patřila která IP adresa)
# Konfigurace DNS
## Windows
- Windows Server
	1) Nainstalujeme roli DNS Server skrze správce serveru
	2) Konfigurujeme ve Správce DNS
		- Máme ikonu DNS s naším serverem a v něm zóny
		- Vytvoření nové zóny pravým kliknutím a New Zone
			- Typ zóny (primary, secondary, stub), integrace s AD...
			- U reverse lookup zóny verze IP protokolu
			- Název zóny nebo network Id pro reverse lookup zónu
			- Zvolení DNS konfiguračního souboru
			- Možnosti dynamických změn (secure, nonsecure...)
		- Lze konfigurovat server nebo zóny
			- U serveru lze nastavit DNS forwarding, rozhraní nebo logy
- Klient
	- Nastavení DNS serveru lze získat pomocí DHCP nebo definovat manuálně v nastavení síťových připojení (funguje zkratka `ncpa.cpl`)
	- Funkčnost lze vyzkoušet pomocí `nslookup <jméno> <adresa-serveru>` nebo `ping`
	- Alternativa k DNS je `C:\Windows\System32\drivers\etc\hosts`
## UNIX-like
- Alternativa je `/etc/hosts` se záznamy `<ip> <název> [alias(y)]`
- Je třeba stáhnout balíček `bind` (`bind9`)
- Před konfigurací se doporučuje udělat zálohu souboru `named.conf`
- Dále se konfigurují options, například (`named.conf.options`)
	- Na jakém portu a adresách naslouchat (`listen-on`)
	- Jaké adresy se smí dotazovat (`allow-query`)
	- Zda má být rekurzivní (`recursion`)
	- Forwardery (`forwarders`)
- Následně vytváříme zóny (konfiguruje se, v jakém souboru se jejich konfigurace nachází)
	- V Ubuntu se většinou jedná o samostatný soubor `named.conf.local`
	- Definujeme také reverzní zóny
```
zone "NAME" IN {
	type master;
	file "FILE";
};
```
- *Kontrolu chyb lze provést pomocí `named-checkconf <file>`*
- Na začátku souboru pro konfiguraci zóny se definuje TTL (doba existence odpovědi v paměti cache), odkaz na doménu a e-mailovou adresu pro zasílání upozornění
	- Záznam SOA (Start of Authority), kde se definuje hlavní názvový server a kde se nachází hlavní informace týkající se zóny
	- Záznam NS, který udává název autoritativního serveru domény
	- Další záznamy
- Je třeba názvovou službu restartovat a nastavit automatické spuštění
- Přidat do firewallu
- Lze otestovat pomocí
	- `dig` nebo `nslookup` nebo `host` nebo `ping`
- Na klientovi se konfiguruje DNS server v `/etc/resolv.conf`
# Konfigurace DHCP
## Windows
- Windows Server
	1) Instaluje se role DHCP Server
		- *Po instalaci je nutné nechat provést post-deployment úlohu vytvoření správcovských skupin*
	2) Konfigurace a správa probíhá skrze aplikaci DHCP
		- Pro vytvoření oboru přidělování adresace a dalších možností je třeba spustit průvodce vytvořením oboru
			- Konfiguruje se
				- Název
				- Rozsah přidělovaných adres a maska
				- Excluded adresy
				- Trvání zápůjčky
				- DNS server
				- (*WINS server*)
		- Následně lze v oboru definovat rezervované adresy
		- DHCP server je nutné autorizovat (pozná se podle zelené barvičky)
- Windows Klient
	- Stačí pouze nastavit automatické získávání adresace (a případně DNS)
## UNIX-like
- Instaluje se balíček `dhcp` (CentOS); `isc-dhcp-server` (Ubuntu)
- Nastavení rozhaní, na nichž má daemon DHCP odpovídat na žádosti o přidělení adresních parametrů se nastavují v `/etc/default/isc-dhcp-server` nebo `/etc/sysconfig/dhcpd` v řádku `DHCPARGS="INTERFACE"`
- Konfigurace DHCP se provádí úpravou `/etc/dhcp/dhcpd.conf`
	- Dělí se na dvě části
		- Globální parametry
			- Konfigurační síťové parametry přiřazované klientům a definuje způsob provádění úloh
		- Deklarace
			- Definuje síťovou topologii, stav klientů, nabízení adres nebo nasazení skupiny parametrů skupině deklarací
- Parametry
```
// Globální
option domain-name "firma.lan";
option domain-name-servers ns1.firma.lan, ns2.firma.lan;
default-lease-time <time (s)>;
max-lease-time <time (s)>;
authoritative;

// Podsítě
subnet <ip> netmask <mask> {
	option routers <ip>;
	options subnet-mask <mask>;
	option domain-search "firmat.lan";
	option domain-name-servers <ip>;
	range <ip> <ip>;
}
```
- Spustit službu a automatické spuštění
- Přidat do firewallu
- Na klientovi se nastavuje
	- CentOS: `/etc/sysconfig/network-scripts/ifcfg-eth0`
	- Ubuntu: `/etc/network/interfaces`
		- Lze použít program `netplan` (upravit `/etc/netplan`)
	- Případně stáhnout `dhclient` a spustit `dhclient <interface>`