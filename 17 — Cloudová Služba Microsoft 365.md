#SW 
#maturita 
# Cloudová Služba Microsoft 365
- základní charakteristika služby Microsoft 365,
- přehled řešení v oblasti produktivity a spolupráce u služby Microsoft 365,
- možnosti nasazení a aktualizace aplikací Microsoft 365,
- správa koncových uzlů, principy správy a možnosti nasazení ve službě Microsoft 365.
# Základní Charakteristika
- Cloudová služba obsahující aplikace pro produktivitu
	- Office 365
	- Pokročilé správy zařízení
	- Inteligentní zabezpečení
	- Inovativní online služby (copilot)
- Pro jednotlivce i firmy
## Enterprise Mobility + Security
- Správa mobilních zařízení a zabezpečení
- Služby
	- **Entra ID**
	- **Microsoft Intune**
	- Azure Information Protection
	- Microsoft Advanced Threat Analytics
## Úrovně Předplatného
- Různé pro různé zákazníky
	- Běžní uživatelé
	- Malé i velké firmy
	- Školy
## Hybridní Styl Práce
- Kombinace prezenční práce a práce mimo pracoviště
- Podporované M365
	- Možnost používat odkudkoliv a kdykoliv
	- Zabezpečené přihlášení (MFA, ochrana proti malware, útokům a ztrátě dat)
	- Správa zařízení zaměstnanců
	- Možnost spolupráce na dálku
		- MS Teams
		- Úložiště (SharePoint a OneDrive)
# Řešení Produktivity a Spolupráce
## Copilot for M365
- Různé komponenty pro integraci
	- LLM
	- Grounding for LLM — Příprava
	- Microsoft Graph
		- Agregátor všech našich dat z aplikací M365
		- Poskytuje je Copilotovi přes API
	- Purview — Stará se o data compliance
- Integrovaný nástroj v aplikacích M365 + podoba Copilot Chat
## Windows 365
- Windows v cloudu s přístupem přes internet
	- Z PC i mobilu
## Oblasti a Produkty
- AI
	- **Copilot Chat, Graph**
- Office
	- **Word, Excel, PowerPoint**, OneNote
- Sdílení, úprava a přístup k souborům
	- **OneDrive**
		- Řeší ukládání, sdílení a spolupráci na souborech
	- **Sharepoint**
		- Publikování aktualit a informací
		- **Správa tvorby, úpravy a sdílení souborů**
		- All-in-one-Intranet
		- Ukládání sdílení a coauthoring dokumentů
- Spolupráce s ostatními
	- **Teams**
	- **Viva Engage**
		- Sociální síť pro členy firme
- Email, kalendáře, kontakty a úkoly
	- **Outlook**
		- Klient pro email a kalendář
	- **Exchange**
		- Server pro synchronizaci outlooku, mailů a kalendářů
- Plánování — Zjednodušení organizace práce, podpora týmové spolupráce a úspora času
	- **Project** — Řízení projetku
	- **Planner** — Týmové plánování
	- **Bookings** — Rezervace schůzek
	- To Do — Správa úkolů
	- **Forms** — Kvízy a ankety
	- Lists — Sledování informací
	- Loop — Společná tvorba obsahu napříč aplikacemi
- Automatizace
	- **Power BI** — Vizualizace a analýza dat
	- **Power Apps** — Tvorba aplikací bez kódu
	- **Power Automate** — Automatizace procesů
- Vizuální design
	- **Clipchamp** — Úprava videí
	- Sway — Interaktivní prezentace
	- **Visio** — Diagramy procesů
	- **Whiteboard**
- Business Applications
	- Dynamics 365
		- Sada aplikací pro řízení firmy
	- Dynamics 365 AI Customer Voice
		- Zpětná vazba od zákazníků
# Nasazení a Aktualizace Aplikací M365
## WaaS (Windows-as-a-Service)
- Moderní způsob správy OS Windows usnadňující nasazení v organizaci
- Možnosti nasazení
	- Moderní
		- Windows Autopilot — Instaluje se OS bez přítomnosti správce
		- In-place upgrade — Upgrade na novější verzi se zachováním dat
	- Dynamické
		- Aktivace pomocí předplatného
			- Možnost přepínaní mezi edicemi podle uživatele
		- Přihlášení do Entra ID s podporou automatické správy mobilních zařízení (MDM)
		- Konfigurace pomocí balíčků
			- Vytvoření balíčků obsahujících aplikace, konfiguraci a nastavení pro jednotlivá zařízení
	- Klasické
		- Instalace nového PC
		- Obnovení PC — Uložení stávajícího OS, přemazání disku a obnova stavu systému
		- Výměna PC — Výměna starého PC za nový s uložením stavu starého PC a obnovou stavu na nový PC
- Typy aktualizací
	- Aktualizace funkcí (Feature updates)
		- Přidávají nové funkce do systémmu
		- Jendou ročně (W10 dvakrát)
	- Aktualizace kvality (Quality updates)
		- Řeší bezpečnost a spolehlivost systému
		- Kumulativní
		- Jednou měsíčně
- Servisní kanály a doručování
	- Kanály
		- Windows Insider
			- Testování nových funkcí v předstihu
		- General Availability Channel
			- Aktualizace funkcí se vydávají každoročně a instalují se okamžitě
		- Long-term servicing channel
			- Pro specializované systémy, které vyžadují stabilitu
			- Nové funkce o 2 až 3 roky později
	- Deployment rings
		- Dělení zařízení do skupin
		- Doporučené skupiny
			- Preview — Vývoj
			- Limited — Testování
			- Broad — Nasazení v celé firmě
## Nasazení a Aktualizace M365 Apps
- Lze je nainstalovat
	- Z cloud portálu
	- Lokálně pomocí Configuration Manageru
	- *Z cloudu pomocí ODT (Office Deployment Tool) z CDN sítě*
- Aktualizační kanály
	- Current Channel
		- Pro uživatele, kteří chtějí nové funkce hned
		- Bezpečnostní updaty 2–3krát měsíčně
	- Monthly Enterprise Channel
		- Aktualizace jednou měsíčně (druhé úterý)
		- Vhodné pro předvídatelnou správu
	- Semi-Annual Enterprise Channel
		- Funkce dvakrát ročně (leden, červenec — druhé úterý)
		- Pro stroje, kde chceme max stabilitu a dlouhé testování
# Správa Koncových Uzlů
## Nástroje pro Centrální Správu
- Microsoft Intue
	- Cloudové řešení
	- Správa zařízení a aplikací
- Configuration Manager
	- On-premise řešení pro správu zařízení v síti
	- Správa aplikací, aktualizací, policy a nástroj pro analýzu stavu zařízení
- Co-Management & Tenant-attach
	- Moderní přístup, který propojuje Configuration Manager s Intune
	- Tenant-attach umožňuje spravovat zařízení z cloudu bez plného zapojení do Intune
- Microsoft Entra ID
	- Cloudová služba poskytující správu identit uživatelů, zařízení a skupin
## Zjednodušení Práce pro IT a Virtualizace
- Endpoint Analytics — Informace a doporučení změn pro koncová zařízení
- Windows Autopilot — Cloudová služba pro instalaci a konfiguraci nových zařízení
- Windows Autopatch — Automatické aktualizace Microsoft produktů
- Intune Admin Center