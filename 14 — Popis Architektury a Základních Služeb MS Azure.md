#SW 
#maturita 
# Popis Architektury a Základních Služeb MS Azure
- Hlavní komponenty architektury Azure
- Výpočetní služby Azure
- Síťové služby Azure
- Služby úložiště Azure Storage
# Hlavní Komponenty Architektury Azure
## Microsoft Azure
- Sada cloudových služeb pro vytváření, správu a nasazování aplikací
	- Podpora řady jazyků, frameworků, nástrojů a služeb pro on-premise, hybridní cloud, cloudová řešení i multicloud
	- Řešení zabezpečení a souladu s předpisy
## Fyzická Infrastruktura
1) Datacentra — budovy s HW, samostatným napájením, chlazením a síťovou infrastrukturou
	- Jsou po celém světě
2) Datacentra jsou seskupeny do oblastí (regionů) nebo zón dostupnosti v nějaké oblasti
	- Jedná se o jedno nebo více datacenter, které jsou blízko sebe a jsou propojeny sítí s nízkou latencí
	- Jedna oblast může mít více zón dostupnosti
		- Jedná se o oddělená datacentra v určitých oblastech
		- Každý zóna je pak tvořena jedním nebo několika datacentry s nezávislým napájením, chlazením...
			- V případě výpadku jedné zóny nevypadne celá oblast
		- Používány k zajištění redundance dat a služeb
3) Páry oblastí
	- Oblasti mohou být spárovány s jinou vzdálenou oblastí (minimálně 300 mil)
	- Například: West US a East US
- Výsostné oblasti (Sovereign Regions)
	- Oddělené instance azure od hlavní instance
	- Z důvodů zákonných nebo z důvodu dodržování předpisů
	- Například: Us Gov Virginia, US Gov Iowa, China East, China North...
## Infrastruktura pro Správu
1) Máme účet
2) Účet může mít jedno nebo více předplatných
	- Jedno předplatné se automaticky vytváří při založení účtu
		- Musí mít alespoň jedno předplatné
	- Více předplatných se může například hodit pro různé pobočky firmy
	- ==Předplatná lze také shlukovat do skupin pro správu==
		- Lze vnořovat do sebe
		- Pro aplikování různých zásad, zajištění přístupu uživatelům k více předplatným...
3) V předplatném lze vytvářet skupiny prostředků
	- Skupiny prostředků do sebe nelze vnořovat
	- Seskupují prostředky
4) Do skupin prostředků pak patří jednotlivé prostředky
	- Prostředek může vždy patřit jen do jedné skupiny prostředků
		- Některé lze mezi skupinami přesouvat
	- Prostředek je základní komponenta v Azure
		- Virtuální počítač, virtuální síť, databáze...
# Výpočetní Služby Azure
## Virtuální Počítače
- Virtuální počítače — **Azure Virtual Machines**
- Jedná se o IaaS řešení
	- Vhodné tehdy, když
		- Chceme mít úplnou kontrolu nad OS
		- Chceme spouštět vlastní software
		- Chceme používat vlastní konfigurace pro hosting
- *Lze vytvořit samostatně nebo již z předpřipraveného obrazu (šablony)*
### Možnosti Využití
- Testování a vývoj — Aplikaci lze testovat v různých operačních systémech a konfiguracích
- Provozování aplikací v cloudu — Pokud nebude aplikace používána, lze vypnout zbytečně běžící počítače a snáze se vyrovnat se změnami požadavků na běh aplikace
- Rozšiřování datacentra do cloudu — Při rozšíření s on-premise sítě do cloudu vytvořením virtuální sítě a virtuálních počítačů
	- Není třeba měnit běhové prostředí naší vlastní aplikace či aplikaci samotnou
- Během obnovení z havárie — Při výpadku vlastního datacentra lze jeho činnost nahradit virtuálními počítači v Azure
### Výhody
- Lze snadno vybrat, které prostředky bude počítač používat
	- Velikost RAM, počet CPU, typ kapacity úložiště, konfigurace sítě...
## Škálování
- Škálování = seskupení virtuálních počítačů za účelem zvýšení dostupnosti, škálování a redundance
### Škálovací Sada
- Škálovací sada virtuálních počítačů — **Virtual Machine Scale Set**
- Skupina několika virtuálních počítačů se stejnou konfigurací vytvořena za účelem vyrovnání zátěže
	- Load balancing
- Rychlá centrální správa, konfigurace a aktualizace virtuálních počítačů
- Počet instancí počítačů se mění automaticky v závislosti na intenzitě jejich využívání či na základě předem definovaných pravidel
- V případě potřeby lze automaticky nasadit load balancer
	- Zajišťuje efektivní využití prostředků
- Používány při řešení výpočetních úloh, big data a kontejnerů
	- *big data — získávání, zpracování a analýza velkých dat pro dokončení úlohy*
### Skupiny Dostupnosti
- Zajišťují dostupnost sítě proti výpadku způsobeného instalací aktualizací či výpadkem sítě nebo napájení
- Virtuální počítače se seskupují se do
	1) Update Domain — Nachází virtuální počítače, které lze najednou restartovat (kvůli aktualizacím...)
		- Počítače v jiné doméně budou při aktualizaci plně funkční
	2) Fault Domain — Nachází počítače, které mají stejné napájení a jsou zapojeny ke stejnému přepínači
		- Distribuce počítačů do více domén zajistí dostupnost pro případ výpadku napájení v jedné doméně
## *Azure Virtual Desktop*
- *Služba **Azure Virtual Desktop***
- *Služba pro virtualizaci plochy a aplikací běžících v cloudu*
- *Verze OS Windows běžícího v cloudu a přístupného odkudkoliv*
- *Zabezpečení řešeno přes Entra ID (dříve Azure AD) s možností MFA a využití RBAC*
- *Díky běhu v cloudu je riziko umístění dat do osobního zařízení minimální*
- *U OS Windows 10 nebo Windows 11 podporuje multi-session*
	- *Možnost současného přihlášení více uživatelů na jeden virtuální počítač*
## *Azure Containers*
- *Jeví se jako instance operačního systému, k níž se lze připojit a spravovat je*
- *Kontejnery jsou oproti VMs  jednodušší a snadno se vytváří, spravují, restartují i zastavují a rovněž umožňují snadné provádění změn v případě potřeby*
	- *Azure podporuje nejrozšířenější platformu Docker*
- *Je možné kontejnery využívat pomocí **Azure Container Instances***
	- *PaaS řešení — umožňuje kontejnery načíst a následně spustit*
- *Využívají se v řešeních používajících architekturu mikroslužeb*
	- *Jednotlivá řešení rozdělena do menších nezávislých celků*
		- *Například: front-end, back-end, databáze*
		- *Rozdělení na části, které se spravují samostatně*
## Azure Functions
- Bezserverové řešení
	- Řízené událostmi
- Naprogramované funkce se spustí při výskytu příslušné události
	- Infrastruktura se neudržuje, když žádná událost neprobíhá
- Škálují se automaticky a platí se pouze za čas CPU potřebný pro běh funkce
- Dělí se na
	1) Stateless — Při každé události se spouští znovu nezávisle na předchozím stavu (výchozí nastavení)
	2) Stateful — Při reakci se funkci předává kontext obsahující aktivitu z předchozího spuštění
## Hostování Aplikací
- Služba: **Azure App Service**
- Vytváření a hostování webových aplikací, úloh běžících na pozadí či REST API v libovolném programovacím jazyce
	- Zákazník nespravuje infrastruktur, ale zaměřuje se na tvorbu a správu aplikací
		- Webové aplikace (ASP.NET, Java, Ruby, Node.js, PHPO, Python)
		- API aplikace (REST aplikace, možnost zabalit a publikovat v Azure Marketplace...)
		- WebJobs — Spuštění aplikace (`.exe`, Java, PHP, Python, Node.js) nebo skriptu (`.cmd`, `.bat`, PowerShell, Bash) ve stejném kontextu jako webová, API nebo mobilní aplikace
			- Často používány pro spouštění úloh na pozadí
		- Mobilní aplikace — Vývoj backendu pro iOS nebo Android
			- Ukládání dat nebo ověřování vůči poskytovatelům sociálních sítí
- Automatické škálování a vysoká dostupnost
- Podpora Windows a Linuxu
- Automatizované nasazování z platformy GitHub, Azure DevOps, Git...
# Síťové Služby Azure
- Zajištění vzájemné komunikace mezi prostředky Azure, uživateli na Internetu a s klientskými počítači v on-premise
- Jedná se o (víceméně) rozšíření stávající on-premise sítě o prostředky zajišťující propojení s ostatními prostředky Azure
- Umožněná je komunikace s koncovými body s veřejnou IP (pro komunikaci v internetu) s privátní IP (pro komunikaci v rámci virtuální sítě)
## Klíčové Funkce
- Izolace a segmentace
	- Možnost tvorby izolovaných sítí (bez připojení k internetu) a podsítí
- Komunikace na internetu
	- Prostředkům lze přiřadit veřejnou IP
- Komunikace mezi prostředky
- Komunikace s prostředky on-premise
	- Připojení point-to-site — Možnost připojení počítače mimo firmu do firemní sítě
		- Šifrované připojení VPD do virtuální sítě Azure
	- Připojení site-to-site — Šifrované připojení on-premise brány nebo zařízení VPN přes internet k bráně **Azure VPN Gateway**
		- Zařízení Azure se jeví, jako by byly v místní síti
		- Více [[#Azure VPN|zde]]
	- [[#Azure ExpressRoute|Azure ExpressRoute]]
- Směrování provozu
	- Standardně mezi subnety, on-premise sítěmi a internetem
	- Lze řešit pomocí routovacách tabulek a protokolem BGP
- Filtrování síťového provozu
	- Skupiny pro zabezpečení (**Network Security Groups**)
		- Definice pravidel pro povolení nebo blokování příchozího a odchozího provozu na základě IP, portů a protokolů
	- Speciální virtuální síťová zařízení plnící nějakou funkci (firewall...)
- Propojení virtuálních sítí
	- Možnost napřímo propojit virtuální sítě pomocí peeringu
		- Propojení nejde do internetu a umožňuje prostředkům komunikovat mezi sebou
## Azure VPN
- VPN Gateway
	- Brána virtuální sítě umístěná ve vyhrazené podsíti virtuální sítě
	- Zajišťuje šifrované tunelové připojení:
		- Datacenter k virtuálním sítím (site-to-site)
		- Jednotlivých zařízení k virtuálním sítím (point-to-site)
		- Virtuálních sítí k jiným virtuálním sítím (network-to-network)
- Dělení
	- Policy-based VPN gateway
		- Pro každý tunel se zadává IP adresa
			- Na jejím základě se šifrují pro každý tunel příslušné pakety
	- Route-based
		- Tunely IPsec mají buď podobu síťového rozhraní nebo virtuálního tunelového rozhraní
		- Příslušné rozhraní pro odesílání se definuje pomocí statického nebo dynamického routingu
		- Přednostně se používá u on-premise zařízení, kvůli větší odolnosti vůči změnám v síti
		- Použití: point-to-site, multisite připojení, koexistence s Azure [[#Azure ExpressRoute|ExpressRoute]]
### Zvýšení Odolnosti
- Vytvoření dvou instancí
	- active/standy — standby přebírá činnost při výpadku active
	- active/active — každá má vlastní veřejnou IP
- ExpressRoute failover
	- VPN slouží jako záloha při výpadku ExpressRoute
- Zone-redundant gateways
	- Nasazení bran VPN a [[#Azure ExpressRoute|ExpressRoute]] v oblastech s podporou zón dostupnosti
## Azure ExpressRoute
- Vyhrazené připojení k Azure
- Rozšíření on-premise sítí do cloudu pomocí přivátního připojení v podobě okruhu ExpressRoute
- Nevyužívá veřejný internet
	- Je spolehlivější a rychlejší
- Stabilní latence a vyšší bezpečnost
## Azure DNS
- Služba: **Azure DNS**
- Překlad názvů prostřednictvím Azure
- Výhody
	- Spolehlivost a výkon
	- Bezpečnost
	- Snadné použití
		- Azure DNS dokáže spravovat záznamy jak pro služby Azure, tak pro externí prostředky
	- Podpora privátních domén
	- Podpora záznamů typu Alias
		- Pro odkaz na prostředky Azure
# Služby Úložiště Azure Storage
- Účet úložiště — jedinečný jmenný prostor pro data Azure Storage
	- Přístupné odkudkoliv pomocí HTTP nebo HTTPS
	- Data zabezpečena, mají vysokou dostupnost, odolnost a škálovatelnost
- Koncový bod pro účet úložiště je pak dán kombinací názvu účtu a koncového bodu služby **Azure Storage**
	- `https://<storage_account_name>.<storage_service_name>`
## Redundance Úložišť
- Azure Storage vždy ukládá několik kopií dat
	- Data jsou vždy ve třech kopiích (minimálně)
- Při výběru řešení je vždy třeba rozhodnout mezi výší nákladů a úrovní dostupnosti
### Locally Redundant Storage (LRS)
- Tři kopie v jednom datacentru
- Nejlevnější
- Ochrana proti selhání serverového racku a disků
### Zone Redundant Storage (ZRS)
- V oblastech s podporou zón dostupnosti
- Synchronní replikace dat přes tři zóny dostupnosti primární oblasti
- Data dostupná i po výpadku zóny
### Redundance v Sekundární Oblasti
- Je možné data kopírovat do sekundární oblasti
	- Ochrana před ztrátou dat kvůli havárii primární oblasti
- Ve výchozím nastavení lze k datům v sekundární oblasti přistupovat až po selhání primární oblasti
	- Je možné povolit přístup pro čtení (pomocí RA-GRS nebo RA-GZRS — RA = read access)
1) Geo-redundant Storage (GRS)
	- Tři kopie dat v primární oblasti (LRS)
	- Asynchronní kopie do sekundární oblasti (LRS)
2) Geo-zone-redundant Storage (GZRS)
	- Tři kopie dat v primární oblasti (ZRS)
	- Asynchronní kopie do sekundární oblasti (LRS)
	- Nejdražší
## Služby Úložišť Azure
### Výhody
- **Odolnost vůči chybám, vysoká dostupnost, bezpečnost, škálovatelnost**, zajištěná správa HW, přístup odkudkoliv (HTTP, HTTPS), podpora jazyků (.NET, Java, Python, PGP...) a **skriptů**, podpora přístupu přes **portál Azure** nebo [[#Azure Storage Explorer|průzkumník úložišť Azure]]
### Typy
- Azure Blobs
	- Vhodné pro ukládání velkého množství binárních nebo textových dat
	- Nestrukturované úložiště
		- Libovolné typy dat
	- Vhodné pro posílání obrázků, dokumentů...
	- Tři úrovně přístupu
		- Hot access — Pro data, k nimž se přistupuje často
			- Nejnižší cena za přístup, ale nejvyšší cena za uložení
		- Cool access — Pro data, k nimž se přistupuje málo (minimálně jednou za 30 dní)
		- Archive access — Pro data, k nimž se přistupuje velmi málo (minimálně jednou za 180 dní)
			- Například zálohy
			- Nejnižší cena za uložení, ale nejvyšší cena za přístup
- Azure Files
	- Sdílení souborů pro on-premise i cloudová řešení
		- Protokoly SMB nebo NFS
	- Sdílené prostředky lze připojit k zařízením v cloudu i on-premise
		- Podporuje Windows, Linux, macOS
	- [[#Azure File Sync]]
- Azure Queue Storage
	- Úložiště pro zprávy zasílané při komunikaci mezi komponentami aplikací
	- Spousta malých dat s krátkou životností
		- Přístup přes HTTP a HTTPS
	- Pro data, které vyžadují další zpracování
		- Ukládá nezpracované zprávy, které se následně asynchronně zpracovávají
	- Často využíváno například s [[#Azure Functions]]
- Azure Disks
	- Svazky úložišť využívající bloky
	- Určené pro virtuální počítače
	- "Běžné disky" s posílenou odolností a dostupností
## Možnosti Migrace Dat
- Migrace infrastruktury, aplikací i dat v reálném čase (**Azure Migrate**) i asynchronně (**Azure Data Box**)
### Azure Migrate
- Pomocník pro migraci on-premise prostředí do cloudu
- Jednotná platforma a nástroje pro spuštění, běh a sledování migrace
### Azure Data Box
- Fyzický přesun velkých objemů dat (až 80 TB)
- Zákazníkovi se dodá fyzické úložiště, na které si data uloží a toto úložiště se pak převeze do datacentra
- Vhodné pro jednorázový přesun dat do Azure...
## Možnosti Přesunu Souborů
### AzCopy
- Nástroj příkazového řádku pro kopírování blobů nebo souborů
- Podpora nahrávání, stahování a kopírování mezi účty úložiště a synchronizace souborů
- **Podpora skriptování**
### Azure Storage Explorer
- Grafické rozhraní
- Stejné funkce jako AzCopy (využíváno na pozadí)
### Azure File Sync
- Nástroj pro centralizaci sdílených souborů v Azure Files
- Zachování kompatibility s Windows Server
- Po instalaci na Windows Server vytváří malou CDN (Content Delivery Network)
	- Automatická synchronizace souborů se soubory v Azure
- Rychlejší přístup k datům lokálně
	- Umožnuje sdílené prostředky uložit do cache serverů Windows Server