#SW
#maturita 
# Základní Charakteristiky a Principy Ovládání Operačního Systému Windows a UNIX-like OS
- charakteristika OS Windows – historie, přehled verzí, architektura, popis základních prvků grafického rozhraní OS Windows, příkazový řádek,
- charakteristika UNIX-like OS – popis a ovládání pomocí grafického rozhraní i terminálu, práce s nápovědou, základní pojmy z oblasti UNIX-like operačních systémů (pojmy distribuce, rodina distribucí, balíček, závislost, repozitář, nástroje pro správu balíčků a další),
- možnosti instalace a upgradu operačních systémů Windows a UNIX-like OS.
# Charakteristika OS Windows
- Multiuser (neserverové verze limitované), multiprocessing, multitasking, multithreading
- Většinou spravované přes GUI
- Proprietrání a komerční od microsoftu
## Historie a Přehled Verzí
- OS Windows byl založen na MS-DOS
	- Dříve pouze základní multitasking a neumožňovaly nastavení přístupových oprávnění ani definování různých uživatelský profilů
	- Windows 1.0 až Windows 3.0
		- Grafické rozhraní nad MS-DOSem, podpora myši...
	- Windows 95, 98 (*98 SE, ME*)
		- Win 95: Nabídka start, hlavní panel, podpora TCP/IP, dlouhých názvů souborů PnP
- Klientské a serverové verze
	- Preemptivní multitasking
	- Původně založeno na NT (New Technology) jádru sloužící jako klient i server
	- Multiuser
	- HAL (Hardware Abstraction Layer)
	- Windows NT 3.1, *NT 3.5, NT 4.0*
	- Windows 2000, XP
		- Active Directory, vylepšený NTFS (ACL), šifrování, Kerberos
		- XP: nástup `x86-64`
- Klientské verze s NT jádrem místo DOS
	- Nejsou multiuser
	- Windows Vista — Řízení uživatelských účtů (UAC), bitlocker
	- Windows 7 — Důraz na výkon a stabilitu
	- Windows 8 — Dotykové ovládání, Start screen Windows Store
	- Windows 10 — Návrat k destopovému rozhraní, aktualizace funkcí (2krát ročně) a aktualizacemi kvality (kumulativní, měsíčně), Edge, integrace s Entra ID, WSL
	- Windows 11 — TPM 2.0, přesun z kontrolních panelů do nastavení
		- Vyřazení `x86-32`
- Windows Server
	- Provoz na serverech
	- Multiuser
	- Využívá `x86-64` (až na první dvě)
	- Windows Server 2003, 2008, 2008 R2
	- Windows Server 2012, 2016, 2019, 2022, 2025
- *Windows 10 IoT Enterprise*
	- *Pro embedded systémy*
- *Windows phone*
## Architektury
- `x86-32`
	- 32 bitů
	- Zastaralé
	- RAM max 4 GB
- `x86-64`
	- 64 bitů
	- Zpětná kompatibilita s `x86-32`
## Základní Grafické Prvky
- Uzavřený proprietární OS od Microsoftu
- Primární užívání systému probíhá skrze GUI
	- Podporuje však GUI i CLI
- Pracovní plocha
	- Hlavní panel (taskbar)
		- Tlačítko start menu, hledání, rychlý přístup ke zvoleným aplikacím, čas, stav sítě, zvukové zařízení, systray
	- Hledání
		- Ve W11 sjednoceno se start menu
		- Hledání aplikací, souborů nebo na internetu
	- Start Menu
		- Odkazy na nainstalované aplikace, upravitelné dlaždice
		- Ovládací prvky na vypnutí, restartování, uzamčení, odhlášení
	- Nastavení
		- Domů, systém, bluetooth a zařízení, síť a internet, přizpůsobení, aplikace, účty, čas a jazyk, hraní, usnadnění, soukromí a zabezpečení, Windows Update
	- Průzkumník souborů
- *Správce zařízení, správa počítače, Správa tisku (tiskové fronty, místní a síťové tiskárny), správce úloh, správa disků, ovládací panely, prohlížeč událostí, konzola služby*
## Příkazový Řádek
- Příkazový řádek
	- CLI
	- Nahrazen powershellem
- Powershell
	- Používá cmdlety
# UNIX-like OS
- Operační systémy kompatibilní s UNIX
	- Podobné UNIX ale nejsou UNIX certifikované
		- UNIX — Obchodní značka
	- Linux, MINIX, OpenBSD, FreeBSD, macOS...
- Modulární — Komponenty lze vyměnit za alternativy
- Multiuser
- Hierarchické souborové systémy
- Mnohé systémy jsou opensource
## Ovládání
### GUI
- Záleží na zvoleném grafickém prostředí
	- GNOME
	- KDE Plasma
	- *Xfce*
- Poskytuje věci jako: desktop, nastavení, hlavní panel...
### CLI
- Může se lišit shellem (například bash, zsh...)
- `clear`, `exit`, `ls`, `cd`, `touch`, `cp`, `mv`, `rm`, `echo`, `cat`, `nano`, `ps` a `pstree` (procesy), `htop` a `top` (CPU a RAM), `du` (disk usage), `df` (disk free), `fdisk`/`gdisk`, `mkfs.<fs>`
#### Nápověda
- `man` — Manuál (seznam podporovaných voleb a jejich vysvětlení)
- Příkazy mohou mít `--help` — Zkrácená verze manuálu
- `/usr/share/doc` — Vzorové ukázka a šablony
	- Užitečné informace, které nejsou v manuálu
- GNU info
	- Nejpodrobnější manuál s odkazy a příklady
## Základní Pojmy
- Distribuce
	- Kernel + balíčky
		- Kernel — Linux kernel = nutný základ pro komunikaci mezi HW a SW
	- Nástroje, knihovny...
	- Open source: Debian, Arch, Gentoo, Fedora, openSuSE...
	- Komerční: Red Hat, SuSE
- Rodina distribucí
	- Distribuce mohou být založené na jiných distribucích
	- Debian -> Ubuntu
	- Red Hat -> CentOS a Fedora
	- Odlišují se balíčkovacími nástroji a balíčky
- Balíček
	- Soubor obsahující software
- Závislost
	- Balíček může záviset na jiných balíčcích
	- Závislosti řeší high-level balíčkovací nástroje
- Repozitář
	- Úložiště balíčků
- Nástorje pro správu balíčků

| Rodiny Distribucí | Low-level | High-level | Typ Souboru |
| ----------------- | --------- | ---------- | ----------- |
| Debian            | `dpkg`    | `apt`      | `.deb`      |
| Red Hat           | `rpm`     | `yum`      | `.rpm`      |
| Arch              |           | `pacman`   | `.tar.zst`  |

# Instalace a Upgrade
## Windows
- Aktuální požadavky
	- W11
		- RAM: 4 GB a víc (W10 1 pro 32-bit a 2 pro 64-bit)
		- Storage: 64 GB a víc (W10 16 pro 32-bit a 20 pro 64-bit)
		- Firmware: UEFI, Secure Boot Capable
		- TPM 2.0
		- 64-bit
- Čistá instalace a upgrade
	- Potřebné instalační médium (`.iso`) — Lze použít i při obnově systému
	- Boot na instalační médium
	- Vybrat edici OS (home, pro, education, enterprise) a volitelně zadat aktivační klíč
	- Upgrade nebo vlastní instalace
		- Vlastní: formátování disků...
	- Úvodní otázky, výběr jazyka, tvorba účtu...
	- Zkontrolovat funkčnost systému, zařízení a ovladačů
- Pokročilá instalace
	- Instalace s klonovaným diskem (nástroj `dism` a pro přípravu systému (základu) pro distribuci `Sysprep`)
	- Soubor s odpověďmi — Soubor `Unattend.xml` uložený mezi instalačními soubory (využit pomocí `setup.exe`)
		- Musí být spuštěno lokálně
	- Instalace ze vzdáleného média — Musí podporovat PXE (preboot execution environment)
		- Windows Deployment Services a Microsoft Deployment Toolkit
- *Tovární nastavení — Z nastavení*
- Upgrade — Windows Update
## UNIX-like
- Instalován z média
	- Lze vzít `.iso` a pomocí aplikace jako rufus připravit instalační médium
	- Instalační prostředí nás provede instalací — Většinou rozdělení disku, volba jazyka, účtu a balíčků, grafické prostředí...
- Upgrade
	1) Pomocí přeinstalace
		- *Některé distribuce vyžadují čistou instalaci (Debian Stable)*
	2) Pomocí správce balíčků
		- Debian: `sudo apt update && sudo apt upgrade`
		- Red Hat: `sudo dnf update`
		- Ubuntu přechod do novější distribuce: `sudo do-release-upgrade`