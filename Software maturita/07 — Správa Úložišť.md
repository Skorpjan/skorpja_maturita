#SW 
#maturita
# Správa Úložišť
- typy a charakteristika místních a síťových úložišť, diskové pole RAID a jeho varianty
- konfigurace diskového pole RAID ve Windows a v UNIX-like OS
- konfigurace prostor úložiště ve Windows a LVM v UNIX-like OS
# Typy a Charakteristika Úložišť
## Rozdělení Podle Umístění
### DAS (Directly Attached Storage)
- Běžný disk v PC
- Rozhraní na připojení
	- SATA
	- NVMe (PCIe/SATA)
	- SAS (Serial Attached SCSI)
	- Legacy
		- IDE/PATA
		- SCSI
### NAS (Network Attached Storage)
- Připojení přes ethernet
- Přístup pomocí
	- SMB (Windows)
	- NFS (Linux)
- Mohou mít webové rozhraní
### SAN (Storage Area Network)
- Vyhrazená síť pro sdílení dat mezi více servery
- Servery ji vnímají jako lokálně připojení disky
- Technologie přenosu
	- Fibre Channel (optika, 16+ GB/s)
	- iSCSI
		- Příkazy přes metaliku a TCP
		- Levné
		- Vyžaduje speciální HW (PCIe karta nebo separátní iniciátor)
# RAID (Redundant Array of Independent Disks)
- Zvýšení výkonu nebo spolehlivosti
- Implementace
	- Hardwarový (speciální řadič, nezatěžuje CPU)
		- Preferované pro velké servery
	- Softwarový (řízení serverem, zatěžuje CPU)
## Varianty
- RAID 0 (striping, prokládání)
	- Data se dělí a zapisují střídavě na různé disky
	- Výhody: Vysoký výkon (čtení i zápis)
	- Nevýhoda: Nulová redundance
- RAID 1 (mirroring, zrcadlení)
	- Obsah se kopíruje identicky na oba disky
	- Výhoda: Odolnost, *rychlé čtení*
	- Nevýhoda: Pouze 50 % kapacity disku
- RAID 5 (striping s paritou)
	- Data i paritní informace se rozkládají na všechny disky
	- Min 3 disky
	- Výhoda: přežije výpadek 1 disku
	- Nevýhoda: pomalejší zápis (výpočet parity)
- RAID 10 (1+0)
	- RAID 1 v RAID 0
	- Vlastnosti: Vysoký výkon i redundance
		- Nejlepší volba pro databáze, ale drahá (poloviční kapacita)
- Hot Spare
	- Náhradní disk zapojený v poli, který čeká
		- Při výpadku se automaticky aktivuje a začne se na něj obnovovat obsah
## Windows
- Správa disků
- Typy disků
	- Základní — Nelze na nich dělat SW RAID
	- Dynamické — Nutné pro SW RAID
- Postup
	1) Převést disky na dynamické
	2) Pravým tlačítkem na nealokované místo -> Vybrat typ
		- Prokládaný, zrcadlený, RAID 5
- Moderní postup je pomocí [[#Windows (Storage Spaces)|storage spaces]]
## UNIX-like
- Nástroj `mdadm` (Multiple Device Administrator)
- Postup
	1) Vytvoření: `mdadm --create /dev/md0 --level=striped --raid-devices=2 /dev/sdb1 /dev/sdc1`
	2) Stav pole se sleduje v `/proc/mdstat`
	3) Konfigurační soubor `/etc/mdadm/mdadm.conf`
# Konfigurace Prostor Úložiště a LVM
## Windows (Storage Spaces)
- Moderní náhrada dynamických disků
- Jedná se o virtualizaci úložiště (máme pooly místo disků)
- Hierarchie
	1) Fyzické disky
		- Fyzické disky různých typů a velikostí
	2) Storage Pool
		- Všechny disky spojeny do jedné velké kapacity
	3) Virtual Disk (Storage Space)
		- Zde se nastavuje odolnost (Resiliency)
			- Simple: RAID 0
			- Mirror: RAID 1
			- Parity: RAID 5
	4) Volume (Oddíl s písmenem)
## UNIX-like (LVM)
- Flexibilní změny velikosti za běhu
- Hierarchie
	1) PV (Physical Volume)
		- Fyzický disk nebo oddíl `pvcreate <disk>`
	2) VG (Volume Group)
		- Skupina spojující více PV do jednoho velkého celku
		- `vgcreate <skupina> <disk>...`
	3) LV (Logical Volume)
		- Logický svazek alokovaný z VG
		- Formátuje se souborovým systémem
		- `lvcreate -L <size> -n <name> <skupina>`