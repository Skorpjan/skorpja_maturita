#SW 
#maturita 
# Adresářové Služby
- základní charakteristika adresářových služeb, Active Directory, pracovní skupina a doména, role FSMO, globální katalog, úroveň funkčnosti,
- základní objekty Active Directory a jejich charakteristika, zásady skupiny
- konfigurace a správa služby LDAP v UNIX-like operačních systémech
# Základní Charakteristika
## Základní Informace
- Centralizované hierarchické databázové systémy
- Určené k následujícím operacím vůči objektům v rámci daného adresáře
	- Vyhledávání
	- Správa
	- Autentizace a autorizace
- Objektem může být
	- Uživatel
	- Skupina
	- Počítač
	- Tiskárna
	- Síťový prvek
	- Soubory / síťové svazky
## Pracovní Skupina
- P2P model
- Žádná centralizovaná správa
- Každý počítač má vlastní databázi uživatelů
	- Autorizace a autentizace probíhá lokálně
- Vhodné v rámci domácnosti nebo malé firmy
## Doména
- Client-server model
- Centralizovaná správa
	- Správa prováděna pomocí řadiče domény (DC — Domain Controller)
- Počítače připojené do AD domény používají databázi uloženou na DC, ale mohou používat stále i svoji vlastní lokální
	- Autorizace a autentizace probíhá vůči DC
	- Používá se jednotné přihlášení (SSO)
- Vhodné do větších sítí s potřebou správy
## Active Directory
- Proprietární technologie Microsoftu
- Poskytuje řadu síťových služeb
	- LDAP
	- Ověřování Kerberos a single sign-on authentication
	- Používání názvů založených na službě DNS
		- AD vyžaduje funkční DNS
	- Centrum pro správu sítě a delegování
- Logicky se dělí na
	- Doménu
	- Strom
	- Les
- Pro přístup mezi doménami je třeba konfigurace vztahů důvěryhodnosti
- Fyzicky se dělí na
	- Místa (sites)
		- Síť nebo několik podsítí
	- Řadiče domény
		- Systém Windows Server obsahující informace o uživatelských účtech a sloužící ke správě domény
## Role FSMO
- Není žádný hlavní řadič AD domény, ale některé operace může v jeden okamžik provádět jen jeden řadič
	- Existuje FSMO (Flexible Single Master Operations)
		- Každý řadič může mít nastavené různé role, které při nedostupnosti tohoto řadiče přecházejí na jiný
- Druhy FSMO rolí
	- Forest FSMO role (1 na les)
		- Schema Master (ovládání aktualizací a modifikací v AD schématu)
		- Domain Naming Master (přidávání a odebírání domén)
	- Domain FSMO role (1 na doménu)
		- RID Master (Správa a alokace SID objektů)
		- PDC (Primary Domain Controller) Emulator
			- Synchronizace času, změny hesel...
		- Infrastructure Master (Aktualizace referencí mezi objekty a doménami)
## Globální Katalog
- Replikuje údaje týkající se objektů ve stromu a v lese
	- Obsahuje pouze jejich částečnou repliku
- Nutný pro přihlašování uživatelů ve více doménovém prostředí
- Standardně se vytváří na prvním řadiči v lese
## Úroveň Funkčnosti
- Určuje dostupné funkce AD
	- Závislé na verzi Windows Serveru
# Základní Objekty v AD
- Objekt má
	- GUID (SID) — 128 bitů
	- Konfigurovatelné atributy
- Uživatel (místní x doménové)
	- Účet
		- Informace o uživateli umožňující mu se přihlásit pomocí doménového přihlášení do počítače nebo služby využívající daný DC
		- Tyto údaje se používají k zjišťování toho, k čemu má uživatel přístup, jaká nastavení na něj mají být aplikována a auditování jeho činnosti
	- Profil
		- Soubor složek obsahující prostředí plochy a nastavení aplikací
		- Obsahuje také použitá síťová připojení (namapované jednotky vedoucí ke sdíleným složká)
		- Může se nacházet lokálně na koncových zařízeních tak na serveru (*lokální x cestovní profil*)
- Skupina
	- Seznam uživatelských účtů nebo počítačů
	- Slouží ke zjednodušení správy oprávnění
	- Typy
		- Se zabezpečením
		- Distribuční
	- Rozsahy
		- Místní doménová (působnost v rámci domény)
		- Globální (působnost v rámci stromu domény)
		- Univerzální (působnost v rámci lesu domén)
	- Některé jsou integrované
		- Domain Admins
		- Domain Users
		- Account Operators
		- Backup Operators
		- Authenticated Users
		- Everyone
	- *Využívá se AGDLP nebo AGUDLP*
- Počítač
	- Používáno k ověření členství počítače v doméně a k přístupu k prostředkům v doméně
	- Lze použít k auditování
	- Každý počítač, který má mít přístup do domény musí mít jedinečný účet počítače
- Organizační Jednotka
	- Slouží k logickému členění objektů
	- Aplikace zásad skupiny
	- Obsahují jiné objekty
	- Lze je vnořovat
## Zásady Skupiny
- Slouží k centrální správě a konfiguraci
	- Lze instalovat aplikace, konfigurovat všechna nastavení systémů (i na úrovni registrů)...
- Lze aplikovat na úrovni počítače, místa (site), domény nebo OU
	- Aplikace probíhá v pořadí
		1) Místní zásady a skupiny
		2) Zásady skupiny na úrovni
			1) Místa
			2) Domény
			3) OU
# Konfigurace a Správa Služby LDAP (Lightweight Directory Access Protocol)
- Adresářová služba
	- Vytváří sdílenou infrastrukturu pro přístup, správu, organizaci a aktualizaci objektů a síťových prvků (uživatelů, skupin, zařízení, emailů...)
- Základem LDAP je záznam (informace, kterou lze jednoznačně identifikovat pomocí DN (Distinguished Name))
- Každý záznam má atribut a každému atributu záznamu je přiřazena jedna nebo více hodnot oddělených mezerou
	- Atributy se označují řetězci (cn - běžný název, mail - emailová adresa)
- Balíčky OpenLDAP `apt install slapd ldap-utils` (Ubuntu) nebo `yum install openldap openldap-servers` (CentOS)
- Je nutné službu automaticky spouštět
	- `systemctl enable slapd` a `systemctl start slapd`
- Je třeba povolit průchod požadavků přes firewall
- Je třeba vytvořit účet správce a přiřadit mu hash z `slappassw`
- Vytvořit soubor LDIF, do kterého se budou následně ukládat záznamy LDAP adresáře
```
dn: olcDatabase={0}config,cn=config
changetype: modify
add: olcRootPW
olcRootPW: {SSHA}PASSWORD_CREATED
```
- Je třeba zkopírovat soubor slapd do `/var/lib/ldap` a nastavit mu správná oprávnění
	- Následně import některých základních schémat LDAP z `/etc/openldap/schema`
- Na klientská zařízení je nutno nainstalovat potřebné knihovny pro zajištění připojení k serveru
	- Většinu zařídí balíček `ldap-auth-config`