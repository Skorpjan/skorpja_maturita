#SW 
#maturita
# Zabezpečení operačních systémů
- bezpečnostní hrozby, malware a ochrana proti malwaru, síťové útoky, sociální inženýrství,
- základní postupy při zabezpečení operačních systémů – zásady zabezpečení, fyzické zabezpečení, metody ochrany a bezpečného odstraňování dat,
- konfigurace zabezpečení a zásad zabezpečení serverů a klientských stanic.
# Bezpečnostní Hrozby
## Malware
- Jedná se o škodlivý program
- Obvykle nainstalován bez vědomí uživatele
- Může
	- Měnit konfiguraci
	- Mazat nebo poškodit soubory
	- Sbírat uživatelská data
	- Otevírat další okna, přesměrovávat prohlížeč
### Typy
- Virus (nejběžnější) — Potřebuje lidskou činnost pro šíření dalších počítačů
	- Připojuje se ke kódu, SW, dokumentům
- Trojský kůň — Vypadá užitečně, ale přináší škodlivý kód
	- Často bezplatné programy nebo hry stažené z internetu
- Adware — Zobrazuje nevyžádané reklamy, přidává lišty nástrojů, neočekávaně přesměrovává webové stránky
- Ransomware — Znemožní přístup k souborům pomocí šifrování a vyžaduje výkupné za dešifrovací klíč
- Rootkit — Používá se k získání přístupu na úroveň správce (je obtížný na odhalení)
- Spyware — Shromažďuje informace o uživateli a odesílá je útočníkům
- Worm — Replikující se program (bez zásahu uživatele), který využívá zranitelnosti v SW, aby se šířil
### Ochrana
#### Antimalwarové Programy
- Detekují a blokují trojské koně, rootkit, ransomware, spyware, keyloggery, adware...
- Neustále vyhledávají známé vzory pomocí databáze signatur
	- Je třeba pravidelně aktualizovat antimalware
	- *Soubory signatur stahovat z webu výrobce (oficiálních mirrorů) pro autentičnost*
- Mohou využívat heuristickou identifikaci malware — Podle specifického chování
#### Náprava Nakažených Systémů
- Při detekci malwaru je odebrán a přesunut do karantény, ale počítač je stále nakažený
- Odstranění může vyžadovat safe mode nebo načtení antimalwaru před spuštěním
- Možná bude nutné kontaktovat specialistu, aby zjistil, jestli je počítač plně vyčištěn nebo naformátovat disk a nainstalovat čistý OS
- Měly by být odstraněny soubory pro obnovení systému — mohou obsahovat nakažené soubory
## Síťové Útoky
### Postup Zneužití Sítě
1) Vyhledávání informací o síti (whois...)
2) Ping sweep pro zjištění aktivních IP adres
3) Port scan pro zjištění aktivních služeb (`nmap`...)
4) Vyhledavač zranitelností pro odhalení typu aplikací a OS (Nipper, Secuna PSI, ...)
5) Odhalení zranitelných služeb a zneužití pomocí Metasploit, Core Impact...
### Typy TCP/IP Útoků
- Denial of Service (DoS)
- Distributed DoS (DDoS) — Amplifikovaný pomocí velkého množství nakažených hostitelů v botnetu
- DNS Poisoning — Hostitel akceptuje falešné DNS záznamy odkazující na škodlivé servery
- Man-in-the-Middle
- Replay — Útočník zachytí paket, pozmění ho a odešle ho dál do původce destinace
- Spoofing — Útočník zfalšuje IP adresu, aby získal přístup k určitým zdrojům
- Syn Flood — DoS
### *Ochrana*
- *Zabezpečení síťových zařízení, defense-in-depth (vrstvy), ACL...*
## Sociální Inženýrství
- Techniky pro získání důvěrných informací od uživatelů
	- Manipulace jednotlivce
- Pretexting — Útočník předstírá, že potřebuje osobní údaje pro potvrzení identity
- Phishing — Podvodné e-maily, které se tváří jako z důvěryhodného zdroje
- Spear Phishing — Cílený phishing
- Spam — Nevyžádaný e-mail
- Something for Something — Útočník si vyžádá osobní údaje výměnou za něco
- Baiting — USB Flash disk s malwarem ponechán na veřejném místě
- Impersonation — Útočník se za někoho vydává
- Tailgating — Útočník následuje autorizovanou osobu, aby pronikl do zabezpečené oblasti
- Shoulder surfing — Útočník se dívá někomu přes rameno, aby odcizil informace
- Dumpster Diving — Útočník hledá důvěrné informace v odpadu
### *Ochrana*
- *Nesdělovat osobní informace, nenechávat přihlašovací údaje na místě, kde by je mohl někdo najít, zamykat si PC, utajované údaje ničit podle zásad organizace*
# Základní Postupy při Zabezpečení OS
## Zásady Zabezpečení
- Security policies
- Množina bezpečnostních cílů, které zajišťují bezpečnost sítě, dat a počítačů v rámci organizace
	- Zásady pro hesla — Hesla musí splňovat minimální požadavky
	- Identifikaci a ověření osob — Postupy ověření a specifikace autorizovaných osob
	- Zásady přijatelného používání
	- Zásady vzdáleného přístupu — Vzdálení uživatel a k čemu mají přístup
	- Zásady údržby sítě
	- Zásady řešení incidentů
- Tvoří IT personál a vedoucí pracovníci
## Fyzické Zabezpečení
- Zabezpečení
	- Přístup do prostor organizace
	- Přístup do vyhrazených prostor
	- Výpočetní a síťové infrastruktury
- Zámky
	- Konvenční (odemyká se vložením klíče do mechanismu kliky)
	- Zámek se závorou (odemyká se vložením do mechanismu nezávislého na klice)
	- Elektronický (odemyká se PINem nebo kombinačním kódem)
	- Tokenový (odemyká se přejetím bezpečnostní karty nebo pomocí čtečky čipů)
	- Biometrický
	- Vícefaktorový
- Mantrap
	- Dvojí dveře, z nichž pouze jedny mohou být najednou otevřeny
		- Předchází tailgatingu
- Zabezpečení HW
	- Ochrana infrastruktury
	- Instalováno v zabezpečených oblastech
	- Kabeláž v chráničkách nebo ve zdech
	- Záleží na tom, jak je zařízení používáno...
	- Může se jednat i o HW klíč, který uzamkne PC pokud je oddělen od uživatele
## Metody Ochrany a Bezpečné Odstranění Dat
- Data — Nejcennější majetek organizace
### Zálohování
- Ukládání kopií dat na záložní médium
	- Mělo by být pravidelné
	- Většinou uloženo offsite
- Windows: backup and restore utility
- macOS: Time Machine
- Linux: `rsync`
### Oprávnění Přístupu
- Omezení přístupu na uživatele nebo skupinu
- Měli by mít přístup pouze k prostředkům, které nezbytně potřebují (principle of least privilege)
### Šifrování
- Transformace dat do nečitelné podoby
- Windows: EFS (Encryption File Storage — Připojen ke specifickému účtu), BitLocker (šifrování celého disku —Využívá TPM), BitLocker To Go (vyměnitelná média)
### Destrukce Dat
- Magnetická média
	- Data wiping software
		- Secure erase
		- Nástroje pro několikanásobné přepsání
	- Demagnetizační hůlka
	- Elektromagnetické demagnetizační zařízení (drahé ale rychlé)
- SSD
	- Secure erase (odstranění pomocí firmwarového příkazu)
- Ostatní
	- Skartovačka nebo spalovací zařízení
- Potřeba se zbavit i mezipaměti tiskáren a dalších zařízení
### Recyklace a Destrukce Disků
- Destrukce — Úplné zničení
- Recyklace — Nové využití smazaného a znovu naformátovaného disku
# Konfigurace Zabezpečení
## Zabezpečení Počítače
- Zamykat počítač
- Kabelové zámky
- Privacy screen
- Zabezpečení BIOS
- Zabezpečení přihlášení do OS
	- Windows: Windows hello (biometrika), PIN, Obrázkové heslo, Dynamic lock (automatické zamknutí po ztrátě komunikace s mobilním zařízením)
- Při obnovení ze zhasnuté obrazovky zobrazit přihlašovací obrazovku
- Uživatelská hesla
	- Každý uživatel heslo, min 8 znaků, čísla, písmena, symboly..., expirace, různý hesla pro různé služby a počítače
- *Místní zásady ve Windows (pokud nejsou v AD)*
	- *Account policies (Password policy, Account Lockout policy — Proti brute-force)*
	- *Local Policies (Audit policy)*
- Správa účtů a skupin
	- Když zaměstnanec opustí organizaci, smazat účet
	- Sledovat časy přihlášení
	- Zaznamenat neúspěšné pokusy o přihlášení
	- Časový limit nečinnosti a zámek obrazovky
- Firewall
	- Ochrana před nežádoucím provozem
	- Host-based nebo síťový prvek
- Web Security
	- Zabezpečené prohlížeče
	- InPrivate Browsing, Pop-up Blocker, SmartScreen Filter, ActiveX Filtering
- Bezpečnost
	- Vypnutí auto-play (automatické spuštění softwaru po vložení vyměnitelného média)
	- Servisní balíčky a bezpečnostní záplaty (aktualizovat)