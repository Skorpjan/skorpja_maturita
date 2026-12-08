#maturita 
#SW 
# Správa Uživatelů a Oprávnění
- Správa uživatelů a skupin v OS Windows
- Přehled oprávnění ve Windows na úrovni souborového systému a na úrovni sdílení
- Správa uživatelů, skupin a oprávnění v UNIX-like OS
- ACL a kvóty v UNIX-like OS
# Správa uživatelů a skupin v OS Windows
- Uživatelé v OS windows mají své domovské adresáře ve složce `C:\Users\<user_name>`
- Při instalaci se vytváří účet správce
- Uživatelé se standardním účtem mohou přistupovat pouze ke svým vlastním souborům a složkám
	- Některé operace vyžadují oprávnění správce
## Kontrolní Panel
- Control Panel > User Accounts > Manage another account
	- Přidávání a odstraňování uživatelů
	- Změna atributů jednotlivých uživatelů
	- Lze měnit heslo...
## UAC
- User Account Control (Řízení uživatelských účtů)
- Sleduje programy na počítači a varuje uživatele v okamžiku, kdyby nějaká operace prováděna programem mohla ohrozit zabezpečení počítače
	- Lze nastavit úroveň upozornění
		- Výchozí: "Upozornit pouze pokud se aplikace pokusí provést změny v počítači"
## Local Users and Group Manager
- Control Panel > Administrative Tools > Computer Management > Local Users and Groups
	- Tvorba uživatelů a skupin, které jsou ukládány lokálně na počítači
	- Umí omezit, co mohou uživatelé nebo skupiny dělat přiřazením práv a oprávnění *(rights and permissions)*
- Výchozí skupiny
	- Administrators — Úplná kontrola nad počítačem
	- Guests — Přístup k počítači prostřednictvím dočasného profilu
		- Ve výchozím nastavení standardně zakázány
	- Users — Standardní operace
### Uživatelé
- Dvojklik na uživatele nebo kliknutí pravým tlačítkem > Properties
	- Otevře dialogové okno s vlastnostmi uživatele
	- Změna nastavení uživatele
	- Uzamknutí účtu
	- Přiřazení účtu do skupiny
	- Oprávnění uživatelů k přístupu k jednotlivým adresářům
- Uživatele lze přidat pomocí pravého kliknutí > New User
	- Nastavení uživatelského jména, celého jména, popisku...
### Skupiny
- Dvojklik na `Groups`
	- Zobrazí všechny skupiny na počítači
- Dvojklik na skupinu
	- Zobrazí vlastnosti skupiny
- Action > New Group
	- Vytváření nové skupiny
## Nastavení
- Nastavení > Účty > Vaše Účty
	- Lze využít k přidávání microsoft účtů
	- Lze využít k přidávání pracovních nebo školních účtů
## Příkazový Řádek
- `gpupdate` — Aktualizace zásad skupiny
- `gpresult` — Zobrazení výsledné sady Zásad skupiny
- `net user` — zobrazení a změna údajů o uživatelích počítače
# Přehled oprávnění ve Windows na úrovni souborového systému a na úrovni sdílení
- Ve výchozím nastavení se oprávnění dědí
	- Lze explicitně zakázat pomocí: Pravé kliknutí na soubor (nebo složku) > Vlastnosti > Zabezpečení > Upřesnit > Zakázat dědičnost
- Máme základní oprávnění
	- Úplné řízení — všechno u měnit + změna oprávnění + možnost převzatí vlastnictví
	- Měnit — číst, zapisovat, spouštět a mazání souborů a složek
	- Zapisovat — změna obsahu souborů, tvorba nových souborů...
	- Číst a spouštět — čtení + spouštění spustitelných souborů
	- Zobrazovat obsah složky
	- Číst — čtení souborů...
	- Oprávnění k zvláštnímu přístupu (speciální oprávnění)
- Dohromady většinou dáváme
	- Měnit + Zapisovat
	- Číst a spouštět + Číst + Zobrazovat obsah složky
- Oprávnění se přidávají tak, že kliknutím na tlačítko `Přidat` přidáme uživatele či skupinu, a dané entitě přiřadíme nějaká oprávnění
- Allow vs Deny
	- Lze upřesnit Allow a Deny pravidla pro jednotlivé uživatele
	- Deny má přednost před Allow
## Sdílení
- Sdílení se dělá ve vlastnostech v tabu `Sdílení`
- Lze omezit počet současných uživatelů
- Lze nastavit oprávnění
- Když uživatel přistupuje ke sdílené složce či souboru, nastaví se mu minimum z oprávnění, která jsou daná souborovým systémem a sdílením
	- Tedy, i kdyby měl uživatel na úrovni souborového systému oprávnění k měnění souborů, nebude soubory při vzdáleném přístupu moct měnit, pokud je u sdílení nastaveno maximálně oprávnění ke čtení
# Správa uživatelů, skupin a oprávnění v UNIX-like OS
- Uživatelé mají (většinou) své domovské adresáře na Linuxech v adresáři `/home/<user_name>`
- Uživatel typu root je uživatel s maximálním přístupem k systému
## Přidávání
- Lze využít příkazů `adduser` a `useradd`
	- Dnes bychom již měli preferovat `adduser`, protože uživateli automaticky přidá shell a domovský adresář
- Při vytváření uživatele se
	1) Vytvoří domovský adresář (pokud ještě není vytvořen)
	2) Do domovského adresáře se nakopírují soubory s proměnnými prostředí (`.bash_logout`, `.bash_profile`, `.bashrc`) a nakopírují se soubory ze skeletonu (`/etc/skel`)
	3) Vytvoří se mail spool (soubor pro práci s maily)
	4) Vytvoří se skupina se stejným jménem (uživatelé mají defaultně primární skupinu s jejich jménem)
	5) Do `/etc/passwd` se uloží informace o účtu
		- `[username]:[User password]:[UID]:[GID]:[Comment]:[Home dir]:[Default shell]`
			- `x` ve sloupci `User password` označuje ochranu heslem (heslo je v `/etc/shadow`)
	6) Informace o skupině se zapíší do `/etc/group`
		- `[Group name]:[Group password]:[GID]:[Group members]`
			- `x` ve sloupci `Group password` znamená, že se heslo nepoužívá
## Úprava
- `usermod`
	- Práce se skupinami uživatele
		- Skupiny se přidávají pomocí `-aG` (append group)
	- `-d` (`--home`) pro změnu domovského adresáře
	- `-s` (`--shell`) pro změnu shellu
	- `-l` (`--lock`) a `-u` (`--unlock`) pro zamknutí a odemknutí
	- `--expiredate` — expirace účtu
- `chage`
	- Práce s heslem
		- Neumí měnit heslo
		- Expirace hesla...
- `passwd` — změna hesla
## Skupiny
- Skupiny lze přidávat pomocí `groupadd`
- Skupiny lze odstranit pomocí `groupdel`
- Pro zobrazení skupin, do kterých uživatel patří lze využít `groups` nebo `id`
### Primární Skupiny
- Uživatel vždy patří do nějaké primární skupiny
	- Uživatel smí mít pouze jednu primární skupinu, ale může patřit do více skupin
- Uživatel může dočasně změnit svou primární skupinu
	- `newgrp [group]`
		- Vytvoří nový shell, ve kterém bude specifikovaná skupina jeho nová primární skupina
## Změna Vlastníka
- `chown <owner> <file>`
	- Za políčko owner lze dosadit `<user>`, `:<group>` nebo `<user>:<group>`
	- User ownera může změnit pouze root
- `chgrp` lze použít pro změnu skupinového vlastníka
	- Může vykonat pouze owner souboru a root
## Oprávnění
- Změna oprávnění se dělá pomocí `chmod [mode] <file>`
### Zápis Oprávnění
- Dělí se na tři části `[User owner][Group owner][Others]`
	- Každá část v sobě má tři oprávnění
		- Read (`r`)
		- Write (`w`)
		- Execute (`x`)
	- Jednotlivé části lze zapsat jako trojici znaků `rwx` případně `-`
		- Například: `rwxr--r--`
			- Znamená, že má user owner práva `read`, `write`, `execute`, zatímco group owner a others mají pouze práva `read`
	- Alternativní zápis je pomocí číslic v osmičkové soustavě
		- `read` — 4
		- `write` — 2
		- `execute` — 1
		- Například: `744` by odpovídalo `rwxr--r--`
- U příkazu `chmod` lze také využít zápisu `chmod [entity][operator][permissions]... <file>`
	- Vybíráme, na koho se aplikují nová oprávnění (`a` — all, `u` — user, `g` — group, `o` — others)
	- Vybíráme operátor (`+` — přidá oprávnění, `=` — nastaví oprávnění, `-` — odebere oprávnění)
	- Vybíráme permissions — využívá se písmenek `r`,`w`,`x`
		- Lze také využít `-` (žádná oprávnění)
	- Například: `chmod u+x newfile.sh`
	- Lze také využít `[entity1]=[entity2]` (například `u=g`)
### Speciální Oprávnění
- SETUID
	- Spustí soubor pod právy vlastníka
	- Využívá se například u `/bin/passwd`
	- Nelze uplatnit na scripty (musí se jednat o binární soubor)
	- Využívá se znaku `s` v místě `x` u uživatele nebo čísla 4 před oprávněními (4XXX)
		- `S` znamená, že má soubor nastavené SETUID, ale nemá povolené spouštění souboru
- SETGID
	- U souboru znamená, že se soubor spustí s oprávněními skupinového vlastníka
	- U adresáře znamená, že budou soubory vytvořené v adresáři vlastněny skupinovým vlastníkem
	- Využívá se znaku `s` v místě `x` u skupiny nebo čísla 2 před oprávněními (2XXX)
		- `S` znamená, že má soubor nastavené SETGID, ale nemá povolené spouštění souboru
- Stickybit
	- Soubory v adresáři může mazat pouze jejich vlastník, root nebo vlastník adresáře
		- Využívá se u sdílených adresář
	- Využívá se znaku `t` v místě `x` u ostatních nebo čísla 1 před oprávněními (1XXX)
		- `T` znamená, že má soubor nastavený Stickybit, ale nemá povolené spouštění souboru
- `chattr`
	- Speciální atributy
		- `i` — immutable
		- `a` — append only
## Změna Uživatele
- `su` — pokud nezadáme uživatele, přihlašujeme se na roota
- `sudo` — dočasné využití oprávnění jiného uživatele (nejčastěji se využívá u roota)
	- Upravuje se příkazem `visudo`
		- Soubor `/etc/sudoers`
			- Definuje, kteří uživatelé (které skupiny) mohou používat `sudo`, za koho mohou spouštět příkazy a na co mohou `sudo` používat
			- `<user> <host>=[run_as] <command>`
# ACL a kvóty v UNIX-like OS
## ACL
- Nejpodrobnější nastavené oprávnění
- Podporováno jen systémovými soubory, které jsou připojeny s volbou `acl`
	- Podpora ACL se dá ověřit pomocí `tune2fs -l <device> | grep "Default mount options:"`
- Typy
	- access ACL — lze použít na soubory i adresáře
	- default ACL — lze použít pouze na adresáře
		- Soubory pak dědí default ACL pokud nemají vlastní ACL
- Příkazy
	- `getfacl <file>` — Aktuální konfigurace ACL
	- `setfacl`
		- Nastavení ACL: `setfacl -m u:<user>:<perm> <file>`
		- Přidělení default ACL: `setfacl -m d:<entity>:<perm> <dir>`
		- Odebrání konkrétního oprávnění: `setfacl -x d:o <file>`
		- Odebrání všech oprávnění: `setfacl -b <file>`
## Diskové Kvóty
- Umožňují uživatelům či skupinám omezit kapacitu disku, kterou mají k dispozici
	- Lze omezit počet inodes
	- Lze omezit kapacitu disku
- Konfigurace
	1) Povolení diskových kvót — připojení souborového systému s volbami `usrquota` nebo `grpquota`
		- Pokud byl souborový systém již připojen, je třeba ho odpojit a připojit
	2) Inicializace a povolení kvót (zakázání pomocí `quotaoff`)
		- `quotacheck -avugc`
		- `quotaon -vu <dir>`
		- `quotaon -vg <dir>`
	3) Nastavení varování (softlimit) na vyčerpání a dosažení kvóty  (hardlimit)
		- `edquota -u <user>` a `edquota -g <group>`
			- Spustí editor pro úpravu kvót
	4) Nastavení grace period
		- `edquota -t`
		- Po spuštění lze aktualizovat hodnoty `Block grace period` a `Inode grace period`, které se uplatňují na celý OS (ne na uživatele/skupinu)
	5) Vytvoření přehledu kvót
		- `repquota -v <path_to_fs>`