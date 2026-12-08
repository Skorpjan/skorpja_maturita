#SW 
#maturita 
# Správa a Řízení Služby Azure
- správa nákladů v Azure, charakteristika nástrojů pro správu nákladů v Azure,
- nástroje a funkce Azure pro správné řízení a zajištění souladu
- nástroje a funkce Azure pro správu a nasazování prostředků
- nástroje pro monitorování prostředí Azure.
# Prenote
- *Se vším lze pracovat v portálu Azure, PowerShellu, Azure CLI, šablonách ARM a REST API*
# Správa Nákladů a Charakteristika Nástrojů
## Faktory Ovlivňující Náklady v Azure
- Náklady patří mezi provozní (OpEx) náklady
	- Infrastruktura pronajímána podle potřeby
- Výši nákladů ovlivňuje
	- Druh prostředků, jejich konfigurace a oblast
		- Poplatky za licence, **typ CPU, počet jader, úložiště**, síťové připojení
	- Využití prostředku během účtovaného období
		- Je možné prostředky rezervovat předem a získat tím slevu
	- Správa prostředků
		- Je třeba odstraňovat nepoužívané prostředky
	- Zeměpisné umístění
		- Různé ceny za napájení a síťový provoz
	- Síťový provoz
		- Ve směru do datacentra je zdarma
		- Z datacentra je zpoplatněn na základě zón
	- Typ předplatného
		- Různá předplatná mají různé ceny za služby
		- Některé 12 měsíců zdarma, jiné vždy zdarma
	- Azure Marketplace
		- Rozhraní umožňující zakoupit hotová řešení a služby postavené Azure
		- Nakonfigurované servery...
## Cenová Kalkulačka
- Odhad nákladů za poskytnutí prostředků Azure
## Nástroj pro Správu Nákladů Azure
- Umožňuje rychlou kontrolu nákladů na prostředky Azure
- Umožňuje tvorbu vlastních varování na základě útraty za prostředky a tvorbu rozpočtů pro automatizovanou správu prostředků
- Grafické zobrazení analýzy nákladů
### Upozornění na náklady (Cost Alerts)
- Obsahuje přehled všech typů upozornění nastavených ve správě nákladů
- Typy nákladů
	- Budget alerts — Upozornění při překročení zadané hodnoty využití
	- Credit alerts — Upozornění při blížícím se vyčerpání finančních prostředků
		- Určeno pro firmy s Enterprise Agreement
	- Department spending alerts — Při překročení zadané kvóty oddělením firmy
- Rozpočet
	- Částka vyhrazená pro útratu na Azure
	- Lze ji nastavit na úrovni předplatného, resource group, typu služby...
	- Při jeho vytvoření se vytvoří i budget alert
## Značky
- Název + hodnota
- Mohou pomoct při správě nákladů
	- Slouží ke značkování příbuzných prostředků
- Lze použít pro
	- Vyhledávání prostředků podle kritérií
	- Optimalizaci nákladů (seskupení prostředků pro účtování nákladů)
	- Třízení prostředků podle důležitosti
	- Třízení dat na základě požadavků na zabezpečení (soukromá/veřejná)
	- Zajištění souladu a správného vedení firmy
		- Označení prostředků, které jsou v souladu s normami a standardy
	- Automatizaci a optimalizaci pracovních procesů
		- Možnost vizualizace prostředků, které jsou součástí komplikovanějších nasazení
- Max 50 značek na zdroj
- Nemá dědičnost
- K vynucení lze použít Azure politiky
# Nástroje a Funkce pro Správné Řízení a Zajištění Souladu
## Microsoft Purview
- Řešení pro řízení a správu at v on-premise, v SaaS a multicloudu
- Automatické objevování dat, třídění citlivých dat a vytváření rodokmenu dat
	- Závislostí mezi nezpracovanými daty a hotovými datovými produkty
- Hlavní součástí jsou funkce M365
	- Pro správu a monitorování dat se používá Teams, OneDrive a Exchange
- Dokáže vytvořit mapu všech dat včetně třídění a rodokmenu, identifikovat umístění citlivých dat, vytvořit bezpečné prostředí pro vyhledávání cenných dat, vytvářet přehledy o uložení a využití, spravovat přístup
## Azure Policy
- Správa zásad pro řízení či audit prostředků
	- Dokáže
		- Podle pravidel vynutit konfiguraci v souladu se standardy firmy
		- Prověřit a označit prostředky, které nejsou v souladu s nastavenými zásadami
		- Zabránit vytvoření prostředků, které nejsou v souladu
		- V některých případech nekompatibilní prostředky opravit
- Na prostředku, skupině prostředků, předplatném...
- Dědičnost
- Řada zásad je nakonfigurována předem
- Iniciativa — Zásada nebo skupina příbuzných zásad pro zajištění určitého cíle
## Zámky Prostředků
- Zabraňují nechtěné změně nebo smazání prostředku
	- Zámky
		- Delete
		- ReadOnly
	- Před modifikací prostředku je jej odstranit
- Na prostředky, skupiny, předplatná
- Dědičnost
## Portál Service Trust
- Webový nástroj
- Zajišťuje přístup k obsahu, nástrojům a dalším prostředkům zabezpečení soukromí a zajištění souladu
- Poskytuje údaje o mechanismu řízení a procesech používaných pro ochranu cloudových služeb a dat zákazníků
# Nástroje a funkce pro Správu a Nasazování Prostředků
## Nástroje pro Správu
- Je k dispozici
	- Portál Azure — Webové grafické rozhraní
	- Azure Cloud Shell — Pracuje v prostředí prohlížeče
		- Azure PowerShell — Cmdlety, které volají Azure REST API
		- Azure CLI — Bash
## Azure Arc
- Zajištění souladu a monitorování v hybridním a multicloudovém prostředí pomocí ARM
- Dokáže
	- Spravovat kompletní prostředí projekcí prostředků nacházejících se mimo Azure o ARM
	- Používat služby Azure a možnosti správy nezávisle na tom, kde se používají
	- Mimo Azure dokáže (jako by byly v Azure) spravovat
		- Servery
		- Clustery Kubernetes
		- *Datové služby Azure*
		- Databáze
		- VMs
## ARM (Azure Resource Manager)
- Služba pro nasazení a správu služeb Azure
- Umožňuje vytváření, aktualizaci a odstranění prostředků v účtu Azure
- Výhody
	- Správa infrastruktury pomocí šablon v JSONu (IaC)
	- Skupinové nasazení, správa a monitorování
	- Možnost opakovaného nasazení
	- Možnost definice závislostí mezi prsotředky
		- Nasadí prostředky ve správném pořadí
### Šablony Azure ARM
- IaC
- Deklarativní formát JSON
	- Prvně je ověřeno, že budou prostředky vytvořeny správně
	- Lze paralelně vytvářet více instancí stejného prostředku
	- Lze definovat žádoucí stav prostředku nebo skript před/po vytvoření
- Výhody
	- Deklarativní (není třeba psát příkazy)
	- Opakovatelnost nasazení
	- Orchestrace nasazení prostředků
	- Možnost rozdělení/vnořování/spojování šablon
	- Možnost rozšíření o skripty
# Nástroje pro Monitorování Prostředků
## Azure Advisor
- Vyhodnocuje využívání prostředků
- Doporučení na
	- Vylepšení spolehlivosti
	- Zabezpečení a výkon
	- Provoz
	- Minimalizaci nákladů
- Doporučení lze realizovat/ignorovat
## Azure Service Health
- Sleduje stav prostředků a celkový stav služby Azure
	- Lze se podívat do historie a kontaktovat podporu
1) Azure Status — Obraz o celkovém stavu ve všech oblastech
	- Informuje o výpadcích
2) Service Health — Konkrétnější pohled na zákazníkem používané služby a oblasti
	- Informace o výpadcích, plánovaných odstávkách služeb a další informace o stavu Azure
	- Může zasílat upozornění na výpadky a plánovanou údržbu
3) Resource Health — Informace o stavu konkrétních prostředků
## Azure Monitor
- Shromažďování, analýza a zobrazování dat včetně případných reakcí na výsledky analýzy
- Dokáže sledovat prostředky Azure, on-premise i multicloudu
- Výsledky lze zobrazit v podobě Azure Monitor **Dashboardu** nebo vlastních pohledů pomocí dotazů v **Power BI** nebo **Kusto**
- Z dat je možné reagovat na kritické události
	- Notifikace přes SMS, e-mail...
### Azure Log Analytics
- Pro zadávání dotazů na data z Azure Monitor
	- Možnost provedení analýzy dat
### Azure Monitor Alerts
- Vydává upozornění při překročení zadané hodnoty
- Upozornění pro monitorování logů nebo metrik a vynucení provedení akce na základě události nebo při překročení
	- Například vytížení CPU na VM > 80 %
#### Action Groups (Akční Skupiny)
- Soubor upozornění a akcí spojených s jednou nebo více událostmi
	- Pro stanovení kontaktu, upozornění a provedení akce
- *Používán i Azure Monitorem, Service Health a Azure Advisor*
## Application Insights
- Monitoring webových aplikací v Azure, on-premise...
- Prováděn
	- Instalací SDK v aplikaci
	- Agentem Application Insights
		- Podporován v C#.NET, VB.NET, Java, JavaScript, Node.js, Python
- Lze monitorovat
	- Počty požadavků, závislostí a chyb
	- Dobu odezvy
	- Počet zobrazení stránek a rychlost načítání
	- Volání AJAX z internetových stránek
	- Počty uživatelů a relací
	- Čítače pro sledování výkonu z OS Windows a Linuxu
		- Využití CPU, paměti, sítě
- Umí aplikaci posílat syntetické požadavky za účelem kontroly stavu během nízkého vytížení