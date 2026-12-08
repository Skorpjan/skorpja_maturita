#SW 
#maturita
# Služby Azure pro Zajištění Identity, Přístupu a Zabezpečení
- Microsoft Entra ID, Microsoft Entra ID Directory Domain Services
- možnosti ověřování ve službě Azure
- podmíněný přístup, přístup na základě rolí,
- model Zero Trust a Defense-in-depth.
# Microsoft Entra ID
- Cloudová adresářová služba
- Správa identity a přístupu na úrovni cloudu
	- Nejen účty ale i správa licencí pro uživatele
- Umožňuje přihlášení k Microsoft aplikacím a vlastním aplikacím
- Dokáže detekovat podezřelé pokusy o přihlášení (například na základě lokace)
- Poskytuje služby jako
	- Ověřování (SSO...)
	- Správa aplikací v cloudu i on-premise
	- Správa zařízení (Intune...)
- Může pomáhat s nasazením a správou on-premise AD
	- Propojení s on-premise řešením probíhá skrze Entra Connect
		- Umožnuje funkce jako SSO, MFA a možnost si samostatně měnit heslo
## Microsoft Entra ID Directory Domain Services
- Poskytuje spravované doménové služby
	- Přidání do domény
	- Zásady skupiny
	- LDAP nebo Kerberos/NTLM ověřování
	- **Zpětná kompatibility pro zastaralé aplikace**
		- Například původně určené pro on-premise řešení
- Integruje se do existujícího tenanta Microsoft Entra
- Vytvořením managed domény se vytvoří jedinečný jmenný prostor (namespace)
	- Do vybrané oblasti Azure se nasadí dva řadiče domény (replica-set)
	- Managed doména pak provádí jednosměrnou synchronizaci z Microsoft Entra ID do Microsoft Entra Domain Services
		- V hybridním řešení se nejdříve synchronizuje Entra Connect s Entra ID, která se následně synchronizuje do Entra Domain Services
		- Možnosti synchronizace mohou být ovlivněny úrovní předplatného
# Možnosti Ověření v Azure
- Heslo
- SSO
	- Jednorázové přihlášení, které uživateli následně umožní přístup k více prostředkům a k více aplikacím od různých poskytovatelů
- Multi-factor authentication (MFA)
	- Uživatel musí využít více faktorů pro přihlášení
		- Například heslo a authenticator aplikaci na mobilním zařízení
- Passwordless authentication
	- Biometrické ověření
		- Azure využívá Windows hello for businesses
	- Využití pouze authenticator aplikace
	- Bezpečnostní klíče
		- Například FIDO2
# Podmíněný Přístup
- Funkce pro povolení přístupu na základě identity uživatele, místa přihlašování a zařízení použitého k přihlašování
- Nabízí sofistikovanější přístup k více faktorovému ověřování
- Při přihlašování uživatele se vyhodnocují různé signály a na jejich základě se povolí přístup, vynutí více faktorové ověření, nebo zamítne přístup
# Přístup na Základě Rolí (RBAC)
- Přístup se uděluje na základě rolí (předdefinovaných nebo vlastních), které jsou uživatelům přiřazeny
- Každá role má přiřazena přístupová oprávnění
- Aplikuje se na obor (scope)
	- U jednotlivých oborů platí dědičnost
	- Obory
		- Skupina pro správu
		- Předplatné
		- Skupina prostředků
		- Prostředek
- Oboru se pak přiřazuje určitá role
- Některé z předdefinovaných rolí jsou
	- Reader
	- Contributor
	- Owner
# Model Zero Trust
- Každý požadavek je považován za nedůvěryhodný
- Základní principy modelu Zero Trust
	- Důsledné ověřování
	- Použití přístupu nejmenšího potřebného oprávnění
	- Vždy předpokládáme, že může dojít k nějakému bezpečnostnímu incidentu
- Vyžaduje po každém, aby se ověřil
	- Přístup se uděluje na základě ověření
# Model Defense-in-Depth
- Model pro ochranu dat a obranu před jejich zcizením neoprávněnými uživateli
- Skládá se z ochranných vrstev
	- Data se nacházejí uprostřed a jsou chráněna okolními vrstvami, které chrání středovou oblast obsahující tato data
	- Pokud útočník prolomí jednu z vrstev, musí ještě prolomit další
- Vrstvy
	1) Fyzické zabezpečení
		- Ochrana přístupu do budovy fyzickými prostředky
			- Man-traps, zámky, vyztužené stěny, kamery...
	2) Identita a přístup
		- Řízení přístupu k infrastruktuře firmy
			- SSO, MFA, audit událostí a změn
	3) Perimeter
		- Ochrana prostředků před síťovými útoky
		- Identifikace útoků, varování a likvidace pomocí ochrany před DDoS a pomocí firewallu
	4) Síť
		- Omezení síťové konektivity na nutné minimum
	5) Výpočetní prostředky
		- Zajištění zabezpečení výpočetních prostředků zabezpečením přístupu k virtuálním počítačům, aktualizací a ochranou koncových uzlů
	6) Aplikace
		- Zajištění bezpečnosti aplikací odhalováním zranitelností v kódu
	7) Data
		- Zajištění ochrany dat pomocí prostředků a procesů zajišťující CIA (důvěrnost, integritu a dostupnost)