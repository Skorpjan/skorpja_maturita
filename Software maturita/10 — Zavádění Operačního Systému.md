#SW 
#maturita
# Zavádění Operačního Systému
- popis spouštěcí sekvence v OS Windows
- popis spouštěcí sekvence v UNIX-like OS
- správci spouštění v OS Windows a UNIX-like OS, možnosti úprav zavádění operačního systému
# Popis Spouštěcí Sekvence v OS Windows
1) Spustíme počítač
2) Provede se inicialiazce UEFI (*dříve BIOS*)
	- UEFI = Unified Extensible Firmware Interface
3) Provede se POST
	- Power On Self Test
	- Základní detekce HW a ověření funkčnosti
4) Spustí se EFI boot manager a načtou se EFI soubory z EFI System Partition (ESP)
	- (*Dříve MBR...*)
	- Hledá se Windows boot manager (`bootmgr.efi`)
5) Spuštění Windows boot managera
6) Čtení BCD (Boot Configuration Data)
	- Konfigurační databáze obsahující informace o dostupných systémech a jejich stavu
7) Systém se podívá, zda je dostupných více OS Windows
	- Pokud ano, zobrazí se nabídka na výběr OS
		- Umí pouze Windows, ne Linux
	- Pokud ne, vybere se automaticky ten jeden
8) Zjistí se, zda je (vybraný) systém šifrován pomocí Bitlockeru
	- Pokud ano, provede se kontrolní součet Bootloaderu, firmwaru a BCD a ověření pomocí jedné ze tří ověřovacích metod
9) Zjistí se, zda je systém v hibernaci
	- Pokud ano, spustí se `Winresume.exe` a načte se hibernační soubor `hiberfil.sys`
	- Pokud ne
		1) Provede se OS detekce HW, spustí se `winload.exe/.efi` pro načtení konfigurace HW, ověření ovladačů a spustí se kernel
			- OS si dělá vlastní podrobnou detekci HW
		2) Spustí se `ntoskrnl.exe` a kernel pak zajistí běh zbytku systému (služby, HAL...)
			- HAL — Hardware Abstraction Layer
				- Vrstva pro odstranění unikátnosti jednotlivých HW zařízení a jejich virtuální zobecnění
			- Session Manager
				- Stará se o nutné věci
					- Inicializace windows registrů — Určují stav a nastavení systému
					- Spuštění `wininit.exe` (spouštění služeb...)
					- Načtení `winlogon.exe` (přihlašovací obrazovka)
					- Načtení uživatelského prostředí, shellu...
10) Přihlásíme se do systému
# Popis Spouštěcí Sekvence v UNIX-like OS
1) Provedou se všechny společné kroky s bootováním Windows
2) Spustí se open-source boot manager GRUB 2 (případně GRUB)
	- GRUB — GRand Unified Boot
	- Je dost přizpůsobivý
		- Umožňuje spouštět Linux, Windows...
	- Konfigurace je v  `/etc/default/grub` (*`/boot/grub/grub.cfg` nebo `/boot/grub2/grub.cfg`*)
		- Update se aplikuje pomocí `grub-update` (debian) nebo `grub2-mkconfig -o /boot/grub2/grub.cfg`
3) Načtení kernelu
	- Kernel může být komprimován z důvodu šetření velikosti (extrakce)
	- Kernel přebírá kontrolu nad systémem, ale zatím může používat pouze věci načtené v RAM
4) `initramfs` (dříve `initrd` tedy init ram disk) se mountne jako dočasný root file systém
5) Kernel spustí skrze `/init` v `initramfs` kernel moduly, nástroje pro správu úložišť a připraví reálný root file systém
	- Také detekce HW a detekce zařízení potřebných pro připojení kořenového adresáře
6) Spouští se init systém s PID 1
	- SysVinit
		- Runlevely
	- Upstart
		- Využívá scripta
	- `systemd`
		- Používá targety
		- Nejvíce používaný a moderní
	- Spouští další procesy (daemony)
		- Spuštěné služby se odvíjí od runlevelů/targetů
# Možnosti Spouštění a Úpravy Zavádění
## OS Windows
- System Configuration (Systémová konfigurace)
	- General
		1) Normal startup (načtení všech zařízení a služeb)
		2) Diagnostic startup (načtení všech základních zařízení a služeb)
		3) Selective (selektivní) startup (vybíráme)
	- Boot
		- Správa spouštění operačních systémů v boot manageru
			- Safe boot (nouzový režim), No GUI...
- Alternativně lze spustit recovery mode kliknutím na restart a shift (*spíš už ne F8*) nebo to lze najít v nastavení
	- Oprava/obnova systému, extrakce dat...
	- Modrá obrazovka (Continue, Turn off your PC, Troubleshoot...)
## UNIX-like OS
- Možnosti se v dnešní době určují pomocí targetů a dříve pomocí run levelů
	- Dnes jsou runlevely symlinky na targety
- Povolení či zákaz služeb pomocí `systemctl` nebo `chkconfig`
	- `systemctl enable/disable` a `systemctl list-dependencies <target>`
	- `chkgconfig --level <level> <service> on/off`
### Run-levely
- Výchozí v `/etc/inittab` a aktuální se mění pomocí `init <runlevel>`
- `0` — **Poweroff**
- `1` — **Single-user** recovery
- `2` — Multi-user bez síťových služeb
- `3` — **Multi-user bez grafiky**
- `4` — Custom
- `5` — **Multi-user + grafika**
- `6` — **Restart**
### Targety
- Výchozí pomocí `systemctl set-default <target>` a aktuální měnit pomocí `systemctl isolate <target>`
- `poweroff.target`
- `rescue.target`
- `multi-user.target`
- `graphical.target`
- `reboot.target`