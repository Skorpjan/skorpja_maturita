#SW 
#maturita 
# Základní Komponenty Cloudu
- cloud computing, modely cloudu, cloud jako model založený na spotřebě
- výhody využívání cloudových služeb
- typy cloudových služeb
# Cloud
## Cloud Computing
- Doručování výpočetních služeb přes internet
	- Virtuální počítače, úložiště, databáze, síťová připojení...
- Proniká také do IoT, ML či AI
- Cloud nám poskytuje cloudový poskytovatel
## Modely
- Privátní cloud — Používaný jednou firmou (zákazníkem)
	- Větší kontrola nad cloudem
	- Nákladnější než veřejný
	- Nemá výhody veřejného cloudu
	- Je přímo ve firmě, nebo mimo firmu, případně spravován třetí stranou
- Veřejný cloud — Spravován, vytvářen a řízen poskytovatelem cloudu třetí strany
	- Přístup si může zařídit kdokoliv
- Hybridní cloud — Varianta veřejného a privátního cloudu (jsou navzájem propojeny)
	- Používá se pro rozšíření stávajících prostředků v interním datacentru nebo pro zabezpečení dat, které není vhodné mít ve veřejném cloudu
	- Odpovědnost za funkčnost se dělí mezi poskytovatele a zákazníka
- Multicloud — Více cloudů dohromady
	- Využívá se například Azure Arc
## Model Založený na Spotřebě
### Dělení Nákladů
- V IT infrastruktuře se náklady dělí na CapEx (kapitálové náklady) a OpEx (provozní náklady)
- Kapitálové — Jednorázové náklady
	- Stavba nového datacentra, nákup serverů...
- Provozní — Opakované výdaje za poskytování služeb či spotřebu zboží
	- Pronájem budov, využívání cloudových služeb...
### Náklady v Cloudu
- Při využívání cloudu se platí pouze za využívání prostředků (OpEx)
	- Výhody
		- Lepší plánování a správa provozních nákladů
		- Efektivnější využití infrastruktury
		- Lepší škálování podle potřeb firmy
		- Žádné počáteční náklady
		- Není třeba kupovat nákladné vybavení
		- V případě potřeby lze snadno přidat další prostředky nebo naopak nevyužité prostředky odebrat
# Výhody
- Vysoká dostupnost
	- Garantovaná ve smlouvě SLA
	- Dostupnost = míra času vyjádřená v procentech, kdy mají uživatelé k dané službě přístup (je dostupná)
- Škálovatelnost
	- Schopnost přidat či odebrat prostředky na základě požadavků při zvýšení/snížení poptávky
		- Optimalizace nákladů za prostředky (platí se pouze za to, co je využíváno)
			- Pay-as-you-go
	- Dva typy
		- Vertikální — Přidání HW (CPU, RAM) do stávajícího virtuálního počítače
			- Zvyšuje se výkon daného prostředku (kontejneru, VM...)
		- Horizontální — Přidání dalších celých virtuálních počítačů
			- Přidávají se další prostředky pro navýšení výkonu
- Elasticita
	- Schopnost reagovat na změny a přizpůsobovat se ("silnější škálovatelnost")
- Spolehlivost
	- Schopnost systému se zotavit při výskytu chyby
- Předpověditelnost
	- Schopnost předpovědět budoucí výkon či náklady
		- Výkon — Pomocí funkcí automatického škálování, vyrovnání zátěže, či vysoké dostupnosti
		- Náklady — Sledování využití prostředků v reálném čase, monitorování efektivity a využití...
			- Pro předpověď lze využít například Pricing Calculator nebo Správu nákladů
- Zabezpečení a soulad s předpisy
	- Při používání IaaS a SaaS je možné pomocí funkcí cloudu zajistit soulad s předpisy a zásadami pro efektivní používání cloudu
		- Aktualizace prostředků na nové standardy...
	- Lze najít cloudové řešení vyhovující požadavkům zákazníka na zabezpečení
	- Poskytovatel dokáže zajistit ochranu proti některým síťovým útokům, jako například DDoS
- Správa Cloudu
	- Správa
		- Možnost automatického škálování a nasazování prostředků
		- Nasazování prostředků pomocí šablon
		- Monitorování stavu prostředků a jejich případná automatická náhrada
		- Automatické zasílání varování na základě nakonfigurovaných parametrů pro sledování výkonu v reálném čase
	- Lze spravovat pomocí
		- Webového portálu
		- Příkazového řádku
		- Pomocí API
		- Pomocí Powershellu
# Typy Cloudových Služeb

![[Pasted image 20260208100542.png]]

- SaaS
	- Software as a Service
	- Zákazník si pronajímá plně funkční aplikaci
		- Například: Email, finanční software, aplikace pro posílání zpráv...
	- Nejméně flexibilní model
		- Zákazník aplikaci pouze využívá
- PaaS
	- Platform as a Service
	- Kompromis mezi IaaS a SaaS
	- Poskytovatel spravuje infrastrukturu, zabezpečení, konektivitu do Internetu, operační systémy, middleware, nástroj pro vývoj a služby business intelligence
	- Obvykle využívají vývojáři aplikací
	- Vhodné pro realizaci vývojového prostředí
- IaaS
	- Infrastructure as a Service
	- Nejflexibilnější řešení
		- Poskytuje maximální kontrolu nad cloudovými prostředky
	- Poskytovatel zajišťuje údržbu HW, síťovou konektivitu a fyzické zabezpečení
		- Pronájem HW v datacentru
	- Zákazník odpovídá za vše ostatní
	- Výhody
		- Snadná migrace z on-premise řešení
		- Vývoj řešení pro testování
		- Vývoj, kde je nutná rychlá replikace
- On-premise
	- Nejedná se o model cloudu — je zde pro porovnání
## Příklady Služeb
- *Tato část sem byla přidána, pro případ, kdyby bylo třeba mluvit o něčem dalším*
- Výpočetní a síťové služby
	- Řešení IaaS
	- Vhodné, když chceme úplnou kontrolu nad OS
		- Spouštění vlastního SW
		- Používání vlastní konfigurace pro hosting
- Hostování aplikací
	- Může se jednat o PaaS
- Virtuální sítě
	- Směrování a filtrování síťového provozu
	- Propojení prvků v cloudu
- Úložiště