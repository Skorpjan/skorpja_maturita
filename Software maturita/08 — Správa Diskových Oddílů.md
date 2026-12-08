#SW 
#maturita 
# Správa Diskových Oddílů
- správa diskových oddílů typu MBR a GPT v OS Windows a UNIX-like OS
- charakteristika a konfigurace nejběžnějších souborových systémů v OS Windows a UNIX-like OS
- nástroje pro sledování využití kapacity disků v OS Windows a UNIX-like OS
# Správa Diskových Oddílů typu MBR a GPT
## MBR (Master Boot Record)
- Používá záznam MBR, který obsahuje informace o rozložení diskových oddílů (má 512 B)
	- Obsahuje zavaděč (boot loader)
- Běžně se používá s BIOS
- Maximálně 4 primární oddíly
- Maximální velikost oddílu jsou 2 TB
- Může použít jakýkoliv počítač
## GPT (GUID Partition Table)
- Založeno na tabulce oddílů
- Vyžaduje UEFI a Windows musí být 64-bit 
- Maximálně 128 primárních oddílů (Windows limitace)
- Teoretická maximální velikost oddílu je 9,4 ZB
- Zálohuje tabulku oddílů
## *Oddíly*
- *Primární (Primary Partition)*
	- *MBR má maximálně 4 primární oddíly*
	- *GPT má všechny oddíly primární*
- *Aktivní (Active Partition)*
	- *MBR má na aktivním oddílu OS*
- *Rozšířený (Extended Partition)*
	- *Pokud chceme na MBR mít více než 4 oddíly*
	- *Primární oddíl může být předělán na Rozšířený oddíl*
	- *Může obsahovat až 23 Logických Disků*
	- *Pouze na MBR*
	- *Pouze jeden na disku*
- *Logický disk*
	- *Pouze MBR*
## Windows
- Nástroj Správa disků
	- Inicializace — Výběr MBR/GPT
	- Pravý klik -> Nový jednoduchý svazek (vytvoření oddíli)
	- Pravý klik na disk -> Převést na dynamický
		- Lze na něm vytvářet více svazků
- `diskpart.exe` (příkazový řádka)
	- `help`
	- `list disk`
	- `select disk <number>`
	- `list partition`
	- `list volume`
## UNIX-like
- MBR — `fdisk`
	- Zobrazení dostupných zařízení: `fdisk -l`
	- `fdisk <device>`
	- Moderní podporuje už i GPT
- GPT — `gdisk`
	- `gdisk <device>`
	- Podporuje i MBR
### Použití
- `p` — Výpis aktuální upravené tabulky
- `n` — Nový oddíl
	- Vybírá se první a poslední sektor (pomocí velikosti)
- `d` — Odstraní oddíl
- `t` — Nastaví typ oddílu
- `w` — Uložení
- `q` — Ukončení bez uložení
# Charakteristika a Konfigurace Nejběžnějších FS
## Souborový Systém
- Představuje způsob ukládání a uspořádání souborů v počítači
	- Spravuje jejich fyzické umístnění na disku
- Ukládá data a metadata
- FAT16
	- File Allocation Table
	- Jednoduchý
	- MS-DOS
	- Svazky max 2 GB
- FAT32
	- Windows 95
	- Soubory max 4 GB, svazky max 32 GB
	- Kompatibilní s většinou OS
- NTFS (New Technology File System)
	- Upřednostňovaný ve Windows
	- Proprietární
	- Odolný vůči chybám
	- Žurnálování (chrání před ztrátou integrity při havárii, zapisuje změny, které se mají provést)
	- Možnost nastavení oprávnění a šifrování
	- Komprese
	- Oddíly o velikosti až 16 EB (na windows implementováno do 8 PB)
- exFAT
	- Optimalizován pro flash disky
	- Maximální velikost souborů je 16 EB, prakticky 128 PB, doporučeno 512 TB
	- Nemá žurnálování
- NFS (Network File System)
	- Síťový souborový systém
- EXT4
	- Vyvinut pro Linuxové jádro
	- Nástupce z řady EXT{,2,3}
	- Žurnálování
	- Maximální velikost souboru je 16 TB a svazku 1 EB
	- Pro ukládání metadat používá inodes
		- Jejich počet určen při formátování a omezuje maximální počet souborů a adresářů
- XFS
	- Žurnálování
	- Používá se pro ukládání dat na discích či diskových polích velkých serverů
## Windows
- Správa disků
	- Vytvoření souborového systému (formátování)
		- Pravým tlačítkem -> Formátovat
			- Rychlé — nepřepisuje se
	- Připojení
		- Pravým tlačítkem -> Změnit písmeno jednotky a cestu
		- Písmena `A-Z`
		- Lze připojit do prázdné složky na NTFS systému
- `diskpart.exe`
	- `list volume`
	- `select volume <number>`
	- `FORMAT FS=<fs> LABEL=<label> QUICK`
## UNIX-like
- `mkfs.<fs> -L <label> <partition>` nebo `mkfs -t <fs> -L <label> <partition>`
- Připojení
	- Každý oddíl připojen k bodu připojení stromu
		- Jednotný adresářový strom
	- `mount <partition> <mount-point> -o <options>`
		- `umount <partition|mount-point>`
		- `mount` zobrazí připojené FS
	- Pro perzistentní připojení použít `/etc/fstab`
```
<label|uuid|device> <mount-point> <fs> <options> <záloha> <pořadí kontroly>
```
- Options
	- `defaults`
	- `noexec`
	- `ro`
	- `rw`
- Připojení síťových souborových systémů
	- Balíčky
		- SMB (`samba-client samba-common cifs-utils`)
		- NFS (`nfs-common` nebo `nfs-utils nfs-utils-lib` pro Red Hat)
	- Cesta ve `fstab` jako `//<ip>/share`
- Swap má  `mkswap`, `swapon` a `swapoff`
- *`fsck` (kontrola)*
# Sledování Využití Kapacity Disků
## Windows
- Průzkumník souborů
	- Tento počítač -> Svazek -> Vlastnosti -> Obecné (zobrazuje volné a využité místo)
- PowerShell
	- `Get-PSDrive` (volné a využité místo)
- Nastavení -> Systém -> Úložiště
	- Lze dohledat volné a využité místo
	- Zobrazuje jednotlivé kategorie jako systémové soubory, nainstalované aplikace, dočasné...
## UNIX-like
- `df`
	- Disk free
	- Zobrazuje celkové využité připojených oddílů souborovým systémem v bajtech
	- `-h` — Human readable (MB, GB...)
	- `-i` — Inodes (zobrazí počet volných a obsazených inodes)
- `du`
	- Disk usage
	- Lze použít pro zjištění, které soubory obsahují nejvíce místa
	- `-h` — Human readable (MB, GB...)
	- `-a` — Zobrazení všech souborů, nejen adresářů