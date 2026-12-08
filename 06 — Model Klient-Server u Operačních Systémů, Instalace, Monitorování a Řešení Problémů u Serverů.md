#maturita 
#SW
#school 
# Model Klient-Server u Operačních Systémů, Instalace, Monitorování a Řešení Problémů u Serverů
 - model klient/server u operačních systémů, role serveru, kritéria pro správný výběr serverových komponent, základní subsystémy serveru
 - monitorování a řešení problémů u serverů s OS Windows a UNIX-like OS včetně vhodných nástrojů
 - technologie a komponenty používané pro zajištění nepřetržitého provozu serveru
 - možnosti vzdáleného přístupu a správy serveru
# Model Klient/Server
- Takto označovány sítě, v nichž figuruje server a klienti
	- Server je počítač, jehož účelem je služby poskytovat
	- Klient je počítač, který služeb využívá
- Ideální pro zabezpečené a spravované sítě ke sdílení dat
- Když se bavíme o síti, v níž využíváme Windows Server, jedná se většinou o model klient/server
# Role Serveru
- Server většinou mívá nějakou hlavní roli
	- Na základě ní se rozhodujeme, jaké prostředky bude server vyžadovat
	- Jedná se o nějaký hlavní úkol (cíl) serveru
- Server může mít i více rolí
	- Souborový, webový, tiskový... server
## Role Windows Serveru
- Sdružení nejběžnejších rolí serverů
- Charakterizují funkci serveru
# Kritéria pro Výběr Serverových Komponent
- Server své služby poskytuje přes síť — bylo by dobré aby měl server dostatečně rychlé síťové připojení
- Server může havarovat — je dobré problémům co nejlépe předejít (redundance...) a zároveň mít prostředky pro obnovu serveru
- Výběr serverových komponent také záleží na roli serveru a na předpokládané zátěži
	- Může se jednat o server pro zákazníky po celém světě nebo třeba o server malé firmy
- ==Server musí být výkonný a spolehlivý==
## Systémové Požadavky Windows Server 2022
- 1,4 GHz 64-bit procesor (kompatibilní se sadou x64)
- 512 MB RAM (pro desktop 2 GB)
- 32 GB Úložiště
- 1 Gbps přenosová rychlost síťovky
# Základní Subsystémy Serveru
- Server má několik subsystémů (Procesor, Paměť, Uložiště, Síťové připojení)
	- Jakmile kterýkoliv z nich selže, havaruje i celý server
	- Nedostatečný výkon některého ze subsystémů může mít negativní dopad na výkon serveru
## Procesor
- Každý počítač obsahuje jeden či více procesorů
	- Integrované obvody sloužící k provádění aritmetických a logických operací
	- "Mozek počítače"
- Rychlost se udává pomocí taktovací frekvence (GHz)
- Většinou se jedná o procesory vícejádrové (obsahují více jader v jednom procesoru)
- Nejznámější výrobci: AMD, Intel
- Všechny novější procesory jsou 64bitové
## Paměť
- **RAM (Random Access Memory)**
- Je volatilní — při výpadku napájení se smaže její obsah
- Nachází se v ní instrukce, k nimž procesor přistupuje napřímo
- Velikost paměti RAM významně ovlivňuje výkon počítače
	- Čím více má server paměti, tím více instrukcí může načíst z disku
## Úložiště
- Například HDD (Hard Disk Drive) nebo SSD (Solid State Drive)
- Servery pro ukládání dat používají nejen lokální disky, ale také třeba NAS (Network-Attached Storage) nebo SAN (Storage Area Network)
## Síťové Připojení
- Bez připojení server nemůže komunikovat s klienty
- Většina serverů má více síťových karet
	- U serverů se většinou jedná o síťové karty s minimální přenosovou rychlostí 10 Gbit/s
## Základní Deska
- Spojuje subystémy dohromady
# Monitorování a Řešení Problémů
- Existuje knihovna ITIL
	- Soubor pravidel a zásad pro správu systémů, IT služeb, vývoj a provoz v oblasti IT
## Metodika
1) Vyhledat problém
2) Vyhodnotit konfiguraci systému
3) Vypsat nebo vysledovat možná řešení a zkusit problém izolovat odstraněním či zakázáním HW či SW
4) Vykonat naplánované operace
5) Prověřit výsledek
6) Zaujmout proaktivní přístup
## Získání Pomoci
- Může nastat problém, který nebudeme schopni vyřešit sami
	- Prohledat internet, zeptat se spolupracovníků a projít oficiální stránky výrobce a stránky microsoftu
	- V případě Linuxu lze využít například nápovědy či man pages
## OS Windows
- Nástroje
	- Správce zařízení
	- Systémové informace
		- `msinfo32.exe`
		- Podrobné údaje o konfiguraci PC, komponentách OS, ovladačích...
	- Prohlížeč událostí
		- `eventvwr.msc` (event viewer)
		- Snap-in (zásuvný) modul MMC
		- Procházení a správa záznamů o událostech
	- Správce úloh
	- Sledování prostředků
		- `resmon.exe` (resource monitor)
	- Sledování výkonu
	- Nástroj pro konfiguraci systému
		- `msconfig.exe`
		- Zjištění problémů při spouštění WIndows
		- Dokáže zakázat spouštění programů a služeb při startu OS
	- Nástroj pro diagnostiku paměti
	- Průvodce řešením problémů
	- Spouštěcí nabídka včetně nouzového režimu
	- Obnova Windows
## UNIX-like
- Sledování využití prostoru na discích
	- `df` — disk free
		- Ukazuje nám typy souborových systémů a jejich zaplněnost (zaplněnost bloků i inodů)
		- Příklad: `df -hTi`
	- `du` — disk usage
		- Můžeme vyhledat soubory a adresáře, které zabírají nejvíce místa
		- Vhodné využívat v kombinaci s příkazem `sort`
	- Oba příkazy mají možnost `-h` (human readable), která převádí velikosti do použitelnějších jednotek (MiB, GiB, TiB...)
- Sledování využití RAM a CPU
	- `top` či `htop`
		- `top` zobrazuje stav systému v reálném čase
	- `free`
		- Zobrazí využití paměti (a prostoru swap)
- Sledování a správa procesů
	- `ps` a `pstree`
		- Všechny aktuálně běžící procesy: `ps -ef`
			- Vhodné filtrovat pomocí příkazu `grep`
	- Procesy lze spravovat pomocí
		- `kill` — zašle signál procesu (například ukončení či pozastavení procesu)
			- Ukončení: `kill -9 <pid>`
- Příčinu výpadku či selhání lze vyzjistit z logů v adresáři `/var/log`
- Správa sítě
	- Balíček `iproute` a její hlavní nástroj `ip`
- Správa úložišť
	- `fdisk` a `gdisk` pro správu oddílů
	- `mkfs`, `tune2fs`... pro správu souborových systémů
	- `/etf/fstab` a `mount`/`umount` pro správu mountingu
# Zajištění Nepřetržitého Provozu
## Dostupnost
- Měří se v procentech

| Dostupnost            | Výpadek za rok | Výpadek za měsíc |
| --------------------- | -------------- | ---------------- |
| 99 %                  | 3,65 dne       | 7,2 hodiny       |
| 99,9 % (three nines)  | 8,76 hodiny    | 43,2 minuty      |
| 99,99 % (four nines)  | 52,6 minuty    | 4,32 minuty      |
| 99,999 % (five nines) | 5,26 minut     | 25,9 vteřin      |
| 99,9999 % (six nines) | 31,5 vteřin    | 2,59 vteřiny     |

## Odolnost Vůči Chybám
- Je třeba zjistit, jaké komponenty pravděpodobně havarují a pravděpodobnost výpadku minimalizovat (například: nepoužívat cloudflare)
	- Disky — použít některou z variant RAID a náhradní disky
	- Napájecí zdroje — redundantní zdroje
	- Síťové karty — redundantní síťové karty
## Cluster
- Seskupení počítačů, které společně pracují jako jeden počítač
- Mohou zajistit odolnost vůči chybám či vyrovnání zátěže (nebo obojí)
	- failover a load-balancing clusters
## Napájení
- Využít například UPS (Uninteruptable Power Supply) případně i záložních generátoru elektřiny
## *Ochrana Dat*
- *Data je třeba zálohovat*
	- *Provádět kopie dat k obnovení původních dat*
	- *Doporučuje se oddělit datové soubory a soubory aplikací*
		- *Soubory aplikací se nemění tak často a není je tedy třeba tak často zálohovat*
	- *Dobré je zálohovat i stav systému*
		- *Spouštěcí soubory, registr a COM, SYSVOL, active directory NTDS.DIT, úložiště certifikátů, uživatelské profily...*
	- *Typy*
		- *Úplná záloha*
		- *Úplná záloha s přírůstkovými zálohami*
		- *Úplná záloha s rozdílovou zálohou*
	- *Windows Server Backup*
- *Stínové kopie sdílených složek*
	- *Automaticky se vytváří záložní kopie dat ve sdílených složkách na vybraných svazcích NTFS a v naplánovaných časech*
	- *Umožňuje získávat přechozí verze souborů a složek*
## Možnosti
 - Zajištění redundance napájení, síťového připojení a případně chlazení
 - Zajištění odolnost úložiště (RAID...)
 - Redundance serveru — službu lze mít na několika lokální serverech nebo ji lze v případě havárie přesunout ke cloudovému poskytovateli...
	 - Lze mít redundanci služby pomocí distributivních systémů jako REDIS
# Možnosti Vzdáleného Přístupu a Správy Serveru
- Vzdálená plocha (remote desktop) a Vzdálená pomoc
	- Umožňuje přístup z jiného počítače
	- Lze používat myš i klávesnici
	- Lze spouštět libovolné programy
- Server lze spravovat například pomocí:
	- Server Manager (Správce Serveru)
		- Slouží k základní konfiguraci serveru
			- Nastavení časové zóny, síťového připojení, názvu serveru, aktivaci, instalaci rolí a funkcí...
	- Ovládací panely (Control Panels) a nastavení
		- Hlavní nástroje pro konfiguraci Windows a hardwaru
		- Systémové informace, název serveru, příslušnost k doméně, nastavení možnosti spuštění...
	- Okna správy pro jednotlivé role a funkce
		- Například správa DNS, DHCP, FTP a HTTP serveru...
	- Správce zařízení
		- Konfigurace HW
	- MMC (Microsoft Management Console)
	- Editace registrů (regedit)