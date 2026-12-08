#SW 
#maturita
# Zálohování a Obnovení Serveru
- zálohování — definice, typy a správa záloh
- možnosti zotavení serveru
- možnosti zálohování ve Windows
- možnosti zálohování v UNIX-like OS — archivace, bitová kopie, rsync
# Zálohování — Definice, Typy a Správa Záloh
## Definice
- Operace, při níž se vytváří kopie dat tak, aby se tyto kopie daly později použít k obnovení původních dat, která se poškodila
- Obnova se může týkat celých výpočetních systémů, disků, několika souborů...
- Dříve se zálohy prováděly na magnetické pásky či optické disky
	- Dnes se většinou používají pevné disky
## Typy
- Úplná záloha
	- Jedna 100% záloha
- Úplná záloha s přírůstkovými zálohami
	- Jedna základní záloha, ke které se pak přidávají změny
- Úplná záloha s rozdílovou zálohou
	- Zaznamenávají se rozdíly mezi zálohami
## Správa Záloh
- Důležité otázky
	- Jak zálohovat
	- Co zálohovat
	- Jak často zálohovat
	- Kam zálohovat
### Plánování Zálohování
- Doporučuje se oddělit soubory aplikací a datové soubory
	- Soubory aplikací není třeba zálohovat tak často
	- Lze tak naplánovat různé strategie zálohování pro oba typy souborů
### Kolování Záloh
- "Jak často zálohovat?"
	- Je třeba zvážit, jak důležitá pro nás data jsou
- Jedno z nejběžnějších schémat je GFS — grandfather-father-son
	- Více kolování záloh (denně, týdně, měsíčně)
### Automatické Plánování
- Je dobré nastavit automatické zálohy
	- Liší se napříč operačními systémy
	- U Windows toto některé nástroje podporují automaticky
	- U Linuxu lze využít automatického plánování úloh pomocí `cron` nebo `systemd` timerů
# Možnosti Zotavení Serveru
- Windows Server na instalačním DVD obsahuje nástroj pro opravu v grafickém rozhraní
	- Umožňuje
		- Provést opravu pomocí dříve vytvořené bitové kopie
		- Spustit příkazový řádek
# Možnosti Zálohování Serveru
## Příkazový Řádek
- Jedná se o nástroje, kterými je možné dělat zálohy pomocí kopírování souborů a celých adresářových stromů, ovšem úplně bych to nedoporučoval
	- `xcopy`
	- `robocopy`
- K zálohování jednotlivých souborů může stačit `copy`
## Sofistikovanější Nástroje
- Windows Server Backup
	- Nabízí méně možností než některé programy třetích stran
- Stínové kopie
	- Určeno na sdílené složky
	- Automaticky vytváří záložní kopie dat ve sdílených složkách na vybraných svazcích NTFS v naplánovaných časech
	- Umožňuje uživatelům získávat předchozí verze souborů
- Program **Windows Zálohování**
	- Zálohování na onedrive
- *Windows 8 a 10 obsahují funkci **Historie Souborů***
	- *Umí zálohovat soubory ve složkách Dokumenty, Hudba, Obrázky, Videa, Plocha*
## Virtuální Servery
- Pokud využíváme virtuální servery, lze vytvářet jejich snapshoty (snímky)
	- Obraz virtuálního počítače v jednom bodě v čase
	- Hyper-V umožňuje udělat až 10 snímků pro jeden počítač
# Možnosti Zálohování v UNIX-like OS — Archivace, Bitová Kopie, `rsync`
- Grafické programy pro Linux
	- Amanda, Bacula, Fwbackups, Dèjá Dup
- Příkazy
	- `cp` (copy)
	- `find` — nedělá zálohy, ovšem lze ho využít k nalezení souborů, které chceme zálohovat
		- Výstup následně můžeme předat jiném příkazu pomocí `|` (pipe)
## Archivace
- Nástroj pro archivaci dokáže z více souborů vytvořit jeden soubor za účelem zálohování na jiné médium nebo posílání přes síť či přes *email*
	- **Archiv nemusí šetřit místo!**
- *`cpio`*
	- *Copy-in-out*
	- *Starší příkaz pro archivaci*
	- *Existuje na všech verzích Linuxů a UNIX*
	- *Automaticky zachovává metadata*
- `tar`
	- Tape archive
	- Umožňuje nám vytvářet archivy, vypisovat co se v archivu nachází a extrahovat věci z archivu
	- Umožňuje několik způsobů komprese
		- `gzip` (`z`) — nejrychlejší, ale má nejhorší výsledky
		- `bzip2` (`j`)
		- `xz` (`J`) — nejnáročnější, ale má nejlepší výsledky
	- Extrahování
		- `tar -x [-f ARCHIVE] [OPTIONS]`
	- Listing
		- `tar -t [-f ARCHIVE] [OPTIONS]`
	- Vytváření
		- `tar -c [-f ARCHIVE] [OPTIONS] [FILE]...`
	- Pro specifikaci adresáře se používá `C`
	- Pro vyloučení souborů se používá `X`
	- Pro specifikaci výsledného souborů se používá `f`
	- Vhodné pro zálohy vybraných adresářů či souborů
- `zip`
	- Linux podporuje příkaz `zip`
### *BTRFS*
- *BTRFS je oblíbený souborový systém pro Linuxy (ale lze využít i na jiných operačních systémech, jako například Windows)*
- *Umí dělat snapshoty ("zálohy")*
## Bitová Kopie
- `dd`
	- Disk duplicate
	- Umí naklonovat či smazat celé diskové oddíly
	- Lze využít k vytvoření kopie dat na vyměnitelných mediích
	- Lze využít k zálohování a obnovení MBR
	- Lze využít k vytvoření souborů o specifické velikosti a vyplnit ho nulami
	- Vhodné pro nepřipojená zařízení, kde neprobíhají žádné IO operace
	- Nevýhody
		- Výsledný obraz bude mít stejnou velikost jako původní disk (diskový oddíl)
	- `dd if=<zdroj> of=<cíl> [bs=<block_size> [count=<block_count>]]`
## `rsync`
- Slouží k synchronizaci dat
- Nástroj pro lokální i vzdálené synchronizování souborů
- Ideální pro zálohování na síťové disky
- `rsync -av <source_dir> <destination_dir>`
	- `-a` — rekurzivní
	- `-v` — verbose
	- `-h` — human readable
- Využívá SSH
	- `-e`
	- `rsync -avzhe ssh <source_dir> <user>@<remote_host>:/<destination_dir>/`
# *Zálohování v Jiných Operačních Systémech*
## *Mac OS*
- *Time machine*
## *Android*
- *Google sync, Onedrive, Drop box, MDM...*
## *iOS*
- *iCloud*