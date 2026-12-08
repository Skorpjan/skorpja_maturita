#SW 
#maturita 
# Operační Systémy v Mobilních Zařízeních
- základní charakteristika a popis rozhraní OS Android a iOS,
- nejběžnější funkce mobilních zařízení,
- možnosti zabezpečení mobilních zařízení.
# Základní Charakteristika
- Mobilní zařízení přicházejí s předinstalovanými aplikacemi pro poskytnutí základních funkcí
	- Aplikace pro telefonování, posílání a odesílání pošty, poslech hudby, přehrávání videa...
- Aplikace musí být kompilovány specificky pro konkrétní OS
## Android
- Vyvíjen Google, open source (od roku 2025 není plně open source)
- Zdroj aplikací v je Google Play (ale lze aplikace stahovat i z webu) (přípona `.apk`)
	- Instalace z třetích stran je lehká
- Vysoká míra přizpůsobení a volnost uživatele
- Aplikace u Android běží v sandboxu a mají pouze ta oprávnění, která jim přiřadil uživatel
## iOS
- Vyvíjen Apple, closed source
- Primární zdroj aplikací je App Store (přípona `.ipa`)
	- Instalace z třetích stran je obtížná
- Má walled garden
	- Uzavřený ekosystém aplikací a zařízení
	- Prostředky hluboce integrované (synchronizace, sdílení, efektivita, komunikace)
	- Přístup je velmi bezpečný a zabraňuje šíření malwaru
- iOS má dlouhodobou podporu starých zařízení (kolem 7 let podpory)
	- I po ukončení podpory dostává bezpečnostní aktualizace
## Rozhraní
- Oba operační systémy nám dávají dotekové rozhraní s limitovanou integrací externích zařízení
### Android
- Android má domovskou obrazovku
	- Ostatní obrazovky jsou dostupné tažením doleva nebo doprava
- Všechny aplikace lze zobrazit tažením nahoru
- Dole na obrazovce máme připnutý výběr aplikací
- Nahoře jsou viditelné ikony (baterie, hodiny, stav Wi-Fi...)
- Tažením dolů můžeme zobrazit oznámení
	- Lze odpovědět na oznámení (dotykem)
	- Lze zahodit oznámení
	- Lze zrušit všechna oznámení
	- Lze nastavit často používaná nastavení (Wi-Fi, Bluetooth...)
	- Lze upravit hlasitost nebo jas obrazovky
- Android míval navigační ikonky a "zpět" a "domů" a "nedávné aplikace", nyní se využívá gest
- Android Material Design
	- Doporučení pro design aplikací od Google
	- Focus na flexibilní a responsivní design
- Android umožňuje instalaci "launcheru", který umožňuje měnit vzhled a chování domácí obrazovky a aplikací
## iOS
- Velmi podobné Android
- iOS již opustil od fyzického tlačítka (nahrazovalo ikonky pro navigaci) a také se ovládá pomocí gest
	- Tlačítko domů provádělo tyto operace:
		- Probuzení zařízení
		- Návrat na domovskou obrazovku
		- Spuštění asistentky Siri nebo ovládání hlasem
- Dřívější verze iOS neměli widgety — Na obrazovku šlo instalovat pouze aplikace a další obsah
- Na domovské obrazovce ikonky nepředstavují zástupce, ale skutečné aplikace
- Oznámení v centru oznámení
- Nejčastěji používaná nastavení
	- Lze přistupovat k nastavením a přepínačům i v případě uzamčení zařízení
		- Letadlo, Wi-Fi, Bluetooth, Nerušit, zamknutí otáčení, jas, přehrávač hudby, přistupovat k Airdrop, zapnout svítilnu, zjistit čas, zobrazit kalendář, spustit fotoaparát
- iOS Spotlight
	- Dává návrhy z různých zdrojů (internet, iTunes, App Store....)
- Apple Human Interface Guidelines
	- Apple poskytuje design guidelines pro dodržení jednotného designu napříč aplikacemi
	- Ovládací elementy mají být dole pro integrace s gesty
# Nejběžnější Funkce
- Telefonování, psaní zpráv...
- Změna orientace obrazovky
	- Může probíhat automaticky (výchozí)
	- Lze vypnout
- Kalibrace obrazovky
	- Jas se nastavuje podle světelnosti v okolí
- Změna jasu
- GPS
- Wi-Fi volání a psaní zpráv
- Platby
	- NFC
	- Premium SMS
	- Direct Mobile Billing
	- Mobilní platby na internetu
- VPN
	- Lze přidávat VPN
- Virtuální hlasoví asistenti
	- Android: Google Assistant (*Google Now*)
		- "Okay Google"
		- Chytrá verze využívá Gemini
	- Apple: Siri
		- "Hey Siri"
		- Chytrá verze využívá Apple Intelligence
# Zabezpečení
## Heslo
- Většina dnešních telefonů používá biometrické údaje spolu s heslem
- iOS
	- PIN (4 až 6 znaků)
	- FaceID
	- IrisID
	- EarlID
	- TouchID
- Android
	- PIN (4 až 8)
	- Gesta
	- Otisk prstu
	- Obličej
	- Bluetooth zařízení
## Chybné Zadání PINu
- Lze nastavit akci po daném počtu nepodařených přihlášení
	- Android: většinou 4 až 12krát
- Běžné chování je dočasné zablokování
- iOS dovoluje smazání všech dat po špatném zadání pinu
- v iOS je bezpečnostní kód použit jako součást šifrovacího klíče celého OS
## Vzdálené Zálohování
- iCloud
- Android cloud backup (Google One)
- OneDrive
- Dropbox
- Pro firmy lze nastavit také pomocí MDM (Mobile Device Management)
## Aplikace Zjišťování Polohy
- Aplikace které sledují mobilní zařízení
- Obě zařízení využívají vlastní aplikace **Find my** (device)
	- Dovoluje sledovat, zamykat, mazat zařízení
	- Po nalezení lze nechat přehrát zvuk, odeslat zprávu
- Různé technologie pro sledování
	- Data, Wi-Fi, Bluetooth
## Antivirus
- Android: Antivirus třetích stran
- iOS: Všechny aplikace běží ve vlastním sandboxu
	- Izolované prostředí od zbytku zařízení
## Rooting a Jailbreaking
- Získání nejvyššího přístupu k systému
- Android: Rooting
	- Přístup k uživateli s právy roota
- iOS: Jailbreaking
	- Dovoluje nám získat neoprávněný přístup k systému
	- Dovoluje nám spustit jakýkoli kód a programy, které chceme
## Aktualizace
- Aktualizace bývají doručovány automaticky jakmile je dostupná aktualizace u výrobce