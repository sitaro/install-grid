# Ansible Inventory - Variablen-Dokumentation

**Projekt:** Oracle Database & DataGuard Installation  
**Datum:** 2025-10-06  
**Version:** 1.0

---

## Inhaltsverzeichnis

1. [Inventory-Struktur](#inventory-struktur)
2. [Host-Gruppen](#host-gruppen)
   - [all - Globale Variablen](#all---globale-variablen)
3. [Gruppen-Variablen](#gruppen-variablen)
   - [dataguard - DataGuard Server](#dataguard---dataguard-server)
   - [restart - Oracle Restart](#restart---oracle-restart)
4. [Host-Variablen](#host-variablen)
5. [Hosts-Definitionen](#hosts-definitionen)
6. [Zusammenfassung](#zusammenfassung-wichtiger-variablen)

---

## Inventory-Struktur

```
inventory/
├── hosts.yaml                          # Hauptinventory
├── group_vars/
│   ├── all/                           # Variablen für alle Hosts
│   │   ├── fs_layout.yml
│   │   ├── host.yml
│   │   ├── iscsi.yml
│   │   ├── secrets.yaml
│   │   ├── software_src.yml
│   │   └── vms.yml
│   ├── dataguard/                     # Variablen für DataGuard-Gruppe
│   │   ├── listener.yml
│   │   ├── oracle.yml
│   │   └── tnsnames.yml
│   └── restart/                       # Variablen für Restart-Gruppe
│       ├── asm.yml
│       └── gi.yml
└── host_vars/
    ├── dataguard01/
    │   └── database.yml
    └── dataguard02/
        └── database.yml
```

---

## Host-Gruppen

### all - Globale Variablen für alle Hosts

#### fs_layout.yml - Filesystem Layout

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `configure_host_disks` | `true` | Aktiviert automatische Disk-Konfiguration |
| `host_fs_layout` | Array | Volume Group und Filesystem-Definitionen |

**Filesystem-Konfiguration:**

```yaml
vgname: vgora
state: present
filesystems:
  - mntp: /u01
    lvname: lvorabase
    lvsize: 25G
    fstype: xfs
  - mntp: /u02
    lvname: lvoradata
    lvsize: 25G
    fstype: xfs
    fsopts: "-m reflink=1 -m crc=1"
disk:
  - device: /dev/sdb
    pvname: /dev/sdb1
```

**Zweck:**
- `/u01` - Oracle Software (Base, Homes, Inventory)
- `/u02` - Oracle Daten (Datafiles, FRA)

---

#### host.yml - Host-Konfiguration

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `configure_public_yum_repo` | `false` | Deaktiviert öffentliche YUM-Repos |
| `configure_motd` | `false` | Deaktiviert MOTD-Konfiguration |
| `autostartup_service` | `true` | Aktiviert Auto-Start für Services |
| `configure_hugepages_by` | `memory` | Hugepages nach Speicher berechnen |
| `size_in_gb_hugepages` | `0` | Hugepages deaktiviert |

**⚠️ Hinweis:** Hugepages sind auf 0 gesetzt für kleine Test-Systeme. In Produktionsumgebungen sollte dieser Wert auf 2-4 GB oder mehr gesetzt werden.

---

#### iscsi.yml - iSCSI-Konfiguration

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `iscsi_target_server` | `iscsi.mathops.info` | iSCSI Target Server |
| `iscsi_target_iqn` | `iqn.2024-01.info.mathops:target1` | iSCSI Target IQN |
| `iscsi_target_port` | `3260` | iSCSI Port (Standard) |

**iSCSI Targets und LUNs:**

Konfigurierte LUNs für shared Storage (z.B. ASM):

| LUN ID | Name | Größe | Verwendung |
|--------|------|-------|------------|
| 0 | iscsi00 | 7.5G | Shared Storage / ASM |
| 1 | iscsi01 | 7.5G | Shared Storage / ASM |
| 2 | iscsi02 | 7.5G | Shared Storage / ASM |
| 3 | iscsi03 | 7.5G | Shared Storage / ASM |
| 4 | iscsi04 | 7.5G | Shared Storage / ASM |
| 5 | iscsi05 | 7.5G | Shared Storage / ASM |
| 6 | iscsi06 | 7.5G | Shared Storage / ASM |
| 7 | iscsi07 | 7.5G | Shared Storage / ASM |

**iSCSI Initiator Names:**

| Host | IQN |
|------|-----|
| oracle01 | `iqn.2024-01.info.mathops:oracle01` |
| oracle02 | `iqn.2024-01.info.mathops:oracle02` |
| oracle03 | `iqn.2024-01.info.mathops:oracle03` |

---

#### secrets.yaml - Passwörter und Credentials

**⚠️ ACHTUNG: Vertrauliche Informationen!**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `token_secret` | `1eec3f34-a498-45cd-aa64-0547504fe9ed` | Proxmox API Token Secret |
| `mos_login` | `mathias.paezolt@opitz-consulting.de` | My Oracle Support Login |
| `mos_password` | `Sw1nFlu3#` | MOS Passwort |
| `default_dbpass` | `Oracle123` | Standard DB-Passwort |
| `db_password_cdb` | `Oracle123` | CDB-Passwort |

**🔐 Sicherheitshinweis:** Diese Datei sollte mit Ansible Vault verschlüsselt werden!

```bash
ansible-vault encrypt inventory/group_vars/all/secrets.yaml
```

---

#### software_src.yml - Oracle Software-Quellen

**Grundkonfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `oracle_stage` | `/u01/stage` | Staging-Verzeichnis |
| `oracle_stage_remote` | `""` | Remote-Staging (leer) |
| `oracle_stage_install` | `{{ oracle_stage }}` | Installations-Staging |
| `is_sw_source_local` | `false` | Software von Remote-Server |
| `oracle_sw_copy` | `true` | Software kopieren aktiviert |
| `oracle_sw_source_www` | `http://oraweb.mathops.info/orasw` | HTTP Software-Quelle |

**Oracle Software Images:**

**Grid Infrastructure 19c:**
```yaml
oracle_sw_image_gi:
  - filename: V982068-01.zip
    version: 19.3.0.0
    creates: install/.img.bin
```

**Database 19c:**
```yaml
oracle_sw_image_db:
  - filename: V982063-01.zip
    version: 19.3.0.0
    creates: install/.img.bin
```

**OPatch Utility:**
```yaml
oracle_opatch_patch:
  - filename: p6880880_190000_Linux-x86-64.zip
    version: 19.3.0.0
```

**Patches:**

| Typ | Patch-ID | Dateiname | Version | Beschreibung |
|-----|----------|-----------|---------|--------------|
| **GI** | 37957391 | p37957391_190000_Linux-x86-64.zip | 19.28.0.0.250715 | GI RU 19.22.0.0.250715 |
| **DB** | 37960098 | p37960098_190000_Linux-x86-64.zip | 19.28.0.0.250715 | DB RU 19.25.0.0.250715 |

**Oracle Verzeichnisstruktur:**

| Variable | Pfad | Zweck |
|----------|------|-------|
| `oracle_inventory_loc` | `/u01/app/oraInventory` | Oracle Inventory |
| `oracle_base` | `/u01/app/oracle` | Oracle Base für Datenbanken |
| `oracle_base_gi` | `/u01/app/gridinfra` | Grid Infrastructure Base |

**Weitere Einstellungen:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `www_download_bin` | `curl` | Download-Tool |
| `install_os_packages` | `true` | OS-Pakete installieren |
| `oracle_sw_copy_patches` | `true` | Patches kopieren |
| `oracle_stage_patches` | `/u01/stage/patches` | Patch-Staging |
| `apply_patches_db` | `true` | DB-Patches anwenden |
| `oracle_patch_download_host` | `oraweb.mathops.info` | Patch-Download-Host |

---

#### vms.yml - VM-Definitionen für Proxmox

**API-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `api_config.api_host` | `proxmox.mathops.de` | Proxmox API Host |
| `api_config.api_user` | `ansible@pam` | API User |
| `api_config.api_token_id` | `automation` | Token ID |
| `api_config.validate_certs` | `false` | Zertifikatsvalidierung deaktiviert |
| `api_config.node` | `pve` | Proxmox Node Name |

**Template-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `template_vmid` | `3082` | Template VM-ID (Oracle Linux 8.10) |
| `delete_vms` | `true` | VMs vor Neuanlage löschen |
| `domain_name` | `mathops.info` | DNS Domain |

**VM-Filter:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `vm_filter_by_tags` | `["oracle"]` | Filter nach Tags (nur oracle-VMs) |
| `vm_filter_by_names` | `[]` | Filter nach Namen (leer) |
| `process_all_vms` | `false` | Nicht alle VMs verarbeiten |
| `run_on_awx` | `false` | Nicht auf AWX ausführen |

**Definierte VMs:**

| Name | VMID | IP-Adresse | Memory | Cores | Tags | DNS-Name |
|------|------|------------|--------|-------|------|----------|
| **oracle01** | 371 | 192.168.30.71/24 | 16 GB | 4 | oracle | oracle01.mathops.info |
| **oracle02** | 372 | 192.168.30.72/24 | 16 GB | 4 | oracle | oracle02.mathops.info |
| **oracle03** | 381 | 192.168.30.81/24 | 16 GB | 4 | oracle | oracle03.mathops.info |
| **dataguard01** | 377 | 192.168.30.77/24 | 16 GB | 4 | dataguard | dataguard01.mathops.info |
| **dataguard02** | 378 | 192.168.30.78/24 | 16 GB | 4 | dataguard | dataguard02.mathops.info |

**Cloud-Init Standard-Konfiguration:**

Alle VMs verwenden folgende Standard-Cloud-Init-Einstellungen:

| Parameter | Wert |
|-----------|------|
| Gateway | `192.168.30.1` |
| Nameserver | `8.8.8.8` |
| User | `ansible` |
| Password | `Sw1nFlu3` |
| SSH-Keys | `ssh-ed25519 AAAA...` |

---

## Gruppen-Variablen

### dataguard - DataGuard Server

#### listener.yml - Oracle Listener

**Listener-Konfiguration:**

```yaml
oracle_listeners_config:
  LISTENER:
    home: db193-si-ee
    address:
      - host: {{ ansible_hostname }}
        protocol: TCP
        port: 1521
```

**Installierte Listener:**

| Listener | Home | Port | Status |
|----------|------|------|--------|
| LISTENER | db193-si-ee | 1521 | present |

---

#### oracle.yml - Oracle Database Installation

**Installations-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `oracle_install_version_db` | `19.3.0.0` | Oracle Version 19c |
| `oracle_edition` | `EE` | Enterprise Edition |
| `oracle_install_option_db` | `INSTALL_DB_SWONLY` | Nur Software-Installation |
| `oracle_database_type` | `SI` | Single Instance (kein RAC) |
| `oracle_home_db` | `/u01/app/oracle/product/19.3.0/dbhome_1` | Oracle Home Pfad |

**Oracle Benutzer und Gruppen:**

| Variable | Wert | Zweck |
|----------|------|-------|
| `oracle_user` | `oracle` | Oracle OS-User |
| `oracle_group` | `oinstall` | Oracle Hauptgruppe |
| `oracle_dba_group` | `dba` | DBA-Gruppe |

**Software-Einstellungen:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `oracle_sw_copy` | `true` | Software kopieren |
| `oracle_sw_unpack` | `true` | Software entpacken |
| `oracle_stage` | `/u01/stage` | Staging-Verzeichnis |
| `oracle_patch_stage` | `/u01/stage/patches` | Patch-Staging |

**Profile-Einstellungen:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `configure_oracle_dotprofile_db` | `true` | Oracle .profile konfigurieren |
| `deploy_ocenv` | `true` | ocenv Tool installieren |
| `ocenv_bashrc_init` | `true` | ocenv in .bashrc initialisieren |

**DB Homes Konfiguration:**

```yaml
db_homes_config:
  db193-si-ee:
    oracle_home: /u01/app/oracle/product/19.3.0/dbhome_1
    imagename: V982063-01.zip
    version: 19.3.0.0
    edition: EE
    state: present
    opatch_minversion: 12.2.0.1.36
    opatch_update: true
    opatch:
      - patchid: 37960098
        patchversion: 19.25.0.0.241015
        filename: p37960098_190000_Linux-x86-64.zip
        state: present
```

**Installierte Homes:**

```yaml
db_homes_installed:
  - home: db193-si-ee
    state: present
    apply_patches: true
```

---

#### tnsnames.yml - TNS-Konfiguration

**TNSNames Dictionary Configuration:**

```yaml
oracle_tnsnames_config:
  ACTIO_DB:
    connect:
      service_name: ACTIO
    address:
      - host: dataguard01.mathops.info
        port: 1521

  ACTIO_STBY_DB:
    connect:
      service_name: ACTIO_STBY
    address:
      - host: dataguard02.mathops.info
        port: 1521
```

**Installierte TNS-Einträge:**

| TNS-Name | Service | Host | Port | Zweck |
|----------|---------|------|------|-------|
| ACTIO_DB | ACTIO | dataguard01.mathops.info | 1521 | Primary Database |
| ACTIO_STBY_DB | ACTIO_STBY | dataguard02.mathops.info | 1521 | Standby Database |

---

### restart - Oracle Restart (Standalone Grid Infrastructure)

#### asm.yml - ASM Diskgroup Konfiguration

**ASM Grundkonfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `device_persistence` | `asmlib` | ASM Disk Verwaltung über ASMLib |
| `oracle_asm_disk_string` | `/dev/oracleasm/disks/*` | ASM Disk Pattern |
| `oracle_asm_init_dg` | `crs` | Initiale/Boot Diskgroup |

**ASM Diskgroups:**

**1. CRS Diskgroup (Boot Diskgroup für Oracle Restart):**

```yaml
- diskgroup: crs
  state: present
  properties:
    - redundancy: external
      ausize: 4
  attributes:
    - name: compatible.rdbms
      value: 11.2.0.4.0
    - name: compatible.asm
      value: "19.0.0.0.0"
  disk:
    - device: /dev/sdc
      asmlabel: crs01
```

**2. DATA Diskgroup (Datenbankdateien):**

```yaml
- diskgroup: data
  state: present
  properties:
    - redundancy: external
      ausize: 4
  attributes:
    - name: compatible.rdbms
      value: 11.2.0.4.0
    - name: compatible.asm
      value: "19.0.0.0.0"
  disk:
    - device: /dev/sdd, asmlabel: data01
    - device: /dev/sde, asmlabel: data02
    - device: /dev/sdf, asmlabel: data03
    - device: /dev/sdg, asmlabel: data04
```

**3. FRA Diskgroup (Fast Recovery Area):**

```yaml
- diskgroup: fra
  state: present
  properties:
    - redundancy: external
      ausize: 4
  attributes:
    - name: compatible.rdbms
      value: 11.2.0.4.0
    - name: compatible.asm
      value: "19.0.0.0.0"
  disk:
    - device: /dev/sdh, asmlabel: fra01
    - device: /dev/sdi, asmlabel: fra02
    - device: /dev/sdj, asmlabel: fra03
```

**Übersicht Diskgroups:**

| Diskgroup | Redundancy | AU Size | Disks | Devices | Zweck |
|-----------|------------|---------|-------|---------|-------|
| **crs** | EXTERNAL | 4MB | 1 | /dev/sdc | Oracle Restart (Boot) |
| **data** | EXTERNAL | 4MB | 4 | /dev/sdd-sdg | Datenbankdateien |
| **fra** | EXTERNAL | 4MB | 3 | /dev/sdh-sdj | Fast Recovery Area |

**ASM Compatibility:**
- `compatible.rdbms`: `11.2.0.4.0`
- `compatible.asm`: `19.0.0.0.0`

---

#### gi.yml - Grid Infrastructure Konfiguration

**Installations-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `oracle_install_option_gi` | `CRS_CONFIG` | Restart-Installation |
| `oracle_install_version_gi` | `19.3.0.0` | Grid Infrastructure Version |
| `oracle_home_gi` | `/u01/app/gridinfra/19` | Grid Infrastructure Home |
| `oracle_gi_cluster_type` | **`STANDALONE`** | ⚠️ Oracle Restart (kein RAC-Cluster!) |
| `oracle_asm_storage_option` | `LOCAL_ASM_STORAGE` | Lokales ASM |
| `oracle_asm_disk_string` | `/dev/oracleasm/disks/*` | ASM Disk Pattern |

**ASM Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `oracle_asm_init_dg` | `crs` | Boot Diskgroup |
| `default_gipass` | `Oracle123` | Grid Infrastructure Passwort |

**Patch-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `apply_patches_gi` | `false` | GI-Patches deaktiviert |
| `patch_before_rootsh` | `true` | Patches vor root.sh |
| `db_version` | `{{ oracle_install_version_gi }}` | DB-Version für OPatch-Filter |

**GI Patches (wenn aktiviert):**

```yaml
gi_patches:
  19.3.0.0:
    opatch_minversion: 12.2.0.1.46
    opatchauto:
      - patchid: 37957391
        state: present
        path: 37957391/37957391
        subpatches: []
```

**Cluster-Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `gi_ignoreprereq` | `true` | Prerequisites ignorieren |
| `run_configtoolallcommand` | `true` | Config Tools ausführen |
| `oracle_scan` | `oracle-scan` | SCAN-Name |
| `oracle_scan_port` | `1521` | SCAN-Port |
| `device_persistence` | `asmlib` | ASMLib verwenden |
| `orasw_meta_cluster_hostgroup` | `dataguard` | Hostgroup für Cluster-Meta |
| **`configure_cluster`** | **`false`** | ⚠️ Kein Cluster (Standalone) |

**⚠️ WICHTIG:** 
- `oracle_gi_cluster_type: STANDALONE` = Oracle Restart (kein RAC)
- `configure_cluster: false` = Keine Cluster-Konfiguration
- Kein VIP erforderlich für Standalone

---

## Host-Variablen

### dataguard01 - Primary Database

**Datei:** `inventory/host_vars/dataguard01/database.yml`

#### Datenbank-Konfiguration: ACTIO

**Basis-Konfiguration:**

| Parameter | Wert | Beschreibung |
|-----------|------|-------------|
| `home` | `db193-si-ee` | Oracle Home Name |
| `oracle_db_name` | `ACTIO` | Datenbankname |
| `oracle_db_type` | `SI` | Single Instance |
| `is_container` | `false` | Keine Container Database |
| `storage_type` | `FS` | Filesystem (kein ASM) |
| `oracle_database_type` | `MULTIPURPOSE` | Datenbank-Typ |
| `state` | `present` | Datenbank soll existieren |

**Storage-Konfiguration:**

| Parameter | Wert | Zweck |
|-----------|------|-------|
| `datafile_dest` | `/u02/oradata` | Datenbankdateien |
| `recoveryfile_dest` | `/u02/fra` | Fast Recovery Area |

**Redo Log Konfiguration:**

| Parameter | Wert |
|-----------|------|
| `redolog_size` | `75M` |
| `redolog_groups` | `3` |

**Listener-Konfiguration:**

| Parameter | Wert |
|-----------|------|
| `listener_name` | `LISTENER` |
| `listener_port` | `1521` |
| `local_listener` | `LISTENER` |

**Archivierung und Backup:**

| Feature | Status | Beschreibung |
|---------|--------|--------------|
| `archivelog` | ✅ `true` | Archivelog Mode aktiviert |
| `flashback` | ✅ `true` | Flashback aktiviert |
| `force_logging` | ✅ `true` | Force Logging aktiviert |

**Statspack:**

```yaml
statspack:
  purgedays: 14
  snaplevel: 5
  state: present
```

**Tablespaces:**

| Name | Size | Autoextend | Next | Maxsize | Content | Bigfile |
|------|------|------------|------|---------|---------|---------|
| system | 10M | ✅ true | 50M | 4G | permanent | ❌ false |
| sysaux | 10M | ✅ true | 50M | 4G | permanent | ❌ false |
| undotbs1 | 10M | ✅ true | 50M | 8G | permanent | ❌ false |
| users | 10M | ✅ true | 50M | 2G | permanent | ❌ false |
| temp | 10M | ✅ true | 50M | 4G | permanent | ❌ false |

**Wichtige Init Parameters:**

| Parameter | Wert | Scope | Beschreibung |
|-----------|------|-------|--------------|
| `audit_trail` | `NONE` | spfile | Audit deaktiviert |
| `processes` | `400` | spfile | Max. Prozesse |
| `sga_target` | `1800M` | spfile | SGA Target |
| `pga_aggregate_target` | `200M` | both | PGA Target |
| `db_recovery_file_dest_size` | `10G` | both | FRA Größe |
| `log_buffer` | `64M` | spfile | Log Buffer |
| `streams_pool_size` | `152M` | spfile | Streams Pool |
| `db_files` | `200` | spfile | Max. DB Files |
| `max_pdbs` | `3` | both | Max. PDBs |
| `clonedb` | `true` | spfile | Clone DB aktiviert |

**DataGuard-spezifische Parameter:**

| Parameter | Wert | Scope | Zweck |
|-----------|------|-------|-------|
| `db_unique_name` | `ACTIO` | both | Eindeutiger DB-Name |
| `fal_server` | `ACTIO_STBY_DB` | both | Standby für FAL |
| `fal_client` | `ACTIO_DB` | both | Primary für FAL |
| `standby_file_management` | `AUTO` | both | Automatische File-Verwaltung |
| `archive_lag_target` | `900` | both | Max. Archive Lag (15 Min) |
| `log_archive_dest_1` | `location=USE_DB_RECOVERY_FILE_DEST` | both | Archive Destination |

**Profiles:**

```yaml
profiles:
  - name: DEFAULT
    state: present
    attributes:
      - name: password_life_time
        value: unlimited
```

**Users:**

| Schema | State | Grants | Zweck |
|--------|-------|--------|-------|
| `dbsnmp` | unlocked | - | Monitoring |
| `c##check_mk` | present | select_catalog_role, create session | Check_MK Monitoring |

**RMAN Jobs:**

```yaml
rman_jobs:
  - name: parameter
  - name: offline_level0
    disabled: false
    weekday: "0"  # Sonntag
    hour: "01"
    minute: "10"
```

---

### dataguard02 - Standby Database

**Datei:** `inventory/host_vars/dataguard02/database.yml`

#### Unterschiede zu dataguard01 (Primary)

**⚠️ Kritische Unterschiede:**

| Parameter | dataguard01 (Primary) | dataguard02 (Standby) |
|-----------|----------------------|----------------------|
| `archivelog` | ✅ `true` | ❌ `false` |
| `flashback` | ✅ `true` | ❌ `false` |
| `db_unique_name` | ✅ `ACTIO` | ❌ **FEHLT** |
| `fal_server` | ✅ `ACTIO_STBY_DB` | ❌ **FEHLT** |
| `fal_client` | ✅ `ACTIO_DB` | ❌ **FEHLT** |
| `standby_file_management` | ✅ `AUTO` | ❌ **FEHLT in init_parameters** |

**🚨 PROBLEM:** dataguard02 fehlen wichtige DataGuard-Parameter!

**Fehlende/falsche Konfiguration auf dataguard02:**

1. **Archivelog sollte aktiviert sein** für Standby
2. **DataGuard-Parameter fehlen komplett:**
   - `db_unique_name` sollte z.B. `ACTIO_STBY` sein
   - `fal_server` sollte auf Primary zeigen: `ACTIO_DB`
   - `fal_client` sollte Standby sein: `ACTIO_STBY_DB`
   - `log_archive_dest_2` sollte auf Primary zeigen

**Empfohlene Korrekturen für dataguard02:**

```yaml
# Sollte auf dataguard02 gesetzt werden:
archivelog: true  # Auch Standby benötigt Archivelog!
flashback: true   # Empfohlen für Standby

# Fehlende init_parameters ergänzen:
init_parameters:
  # ... bestehende Parameter ...
  - name: db_unique_name
    value: 'ACTIO_STBY'
    scope: both
    state: present
  - name: fal_server
    value: 'ACTIO_DB'
    scope: both
    state: present
  - name: fal_client
    value: 'ACTIO_STBY_DB'
    scope: both
    state: present
  - name: log_archive_dest_2
    value: 'service=ACTIO_DB ASYNC valid_for=(ONLINE_LOGFILES,PRIMARY_ROLE) db_unique_name=ACTIO'
    scope: both
    state: present
```

---

## Hosts-Definitionen

**Datei:** `inventory/hosts.yaml`

### Gruppe: proxmox_hosts

**Host:** `proxmox.mathops.de`

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `proxmox_api_host` | `proxmox.mathops.de` | API Host |
| `proxmox_api_token_id` | `{{ vault_proxmox_token_id }}` | Token ID aus Vault |
| `proxmox_api_token_secret` | `{{ vault_proxmox_token_secret }}` | Token Secret aus Vault |
| `proxmox_api_validate_certs` | `false` | Zertifikatsvalidierung |
| `proxmox_node` | `pve` | Node Name |
| `proxmox_storage` | `local-lvm` | Storage für VMs |
| `proxmox_iso_storage` | `local` | Storage für ISOs |

---

### Gruppe: oracle_nodes

**Hosts und Konfiguration:**

| Host | IP | Node Role | Instance Name | Python Interpreter |
|------|----|-----------|--------------|--------------------|
| oracle01 | 192.168.30.71 | node1 | oracle1 | /usr/libexec/platform-python |
| oracle02 | 192.168.30.72 | node2 | oracle2 | /usr/libexec/platform-python |
| oracle03 | 192.168.30.81 | node3 | oracle3 | /usr/libexec/platform-python |

**Gemeinsame Konfiguration:**

```yaml
ansible_eth1:
  ipv4:
    address: "127.0.0.1"
    network: "127.0.0.0"
```

**Hinweis:** Dummy-Interface für Oracle-Rollen (Interconnect-Simulation)

---

### Gruppe: restart

**Hosts:** `oracle01`, `oracle03`

**Konfiguration:**

| Variable | Wert | Beschreibung |
|----------|------|--------------|
| `ansible_user` | `ansible` | SSH-User |
| `ansible_ssh_private_key_file` | `~/.ssh/id_ed25519` | SSH Private Key |
| `ansible_ssh_common_args` | `-o StrictHostKeyChecking=no` | SSH Optionen |
| `ansible_python_interpreter` | `auto_legacy_silent` | Python Interpreter |
| `configure_interconnect` | `false` | Kein Interconnect (Standalone) |

**Cluster-Nodes (für Metadaten):**

```yaml
oracle_cluster_nodes:
  - name: oracle01
    ip: 192.168.30.71
    vip: 192.168.30.81
    private_ip: 192.168.31.71
  - name: oracle02
    ip: 192.168.30.72
    vip: 192.168.30.82
    private_ip: 192.168.31.72
```

**⚠️ Hinweis:** Trotz `oracle_cluster_nodes`-Definition ist dies **KEIN RAC-Cluster** (`configure_cluster: false`, `oracle_gi_cluster_type: STANDALONE`)

---

### Gruppe: iscsi_targets

**Host:** `iscsi.mathops.info`

| Variable | Wert |
|----------|------|
| `ansible_host` | `iscsi.mathops.info` |
| `ansible_user` | `ansible` |
| `ansible_ssh_private_key_file` | `~/.ssh/id_ed25519` |

---

### Gruppe: dataguard

**Hosts und Konfiguration:**

| Host | IP | FQDN | Hostname | Domain |
|------|----|----|----------|--------|
| dataguard01 | 192.168.30.77 | dataguard01.mathops.info | dataguard01 | mathops.info |
| dataguard02 | 192.168.30.78 | dataguard02.mathops.info | dataguard02 | mathops.info |

**Gemeinsame Variablen:**

| Variable | Wert |
|----------|------|
| `ansible_user` | `ansible` |
| `ansible_ssh_private_key_file` | `~/.ssh/id_ed25519` |
| `ansible_ssh_common_args` | `-o StrictHostKeyChecking=no` |
| `ansible_python_interpreter` | `/usr/libexec/platform-python` |

**Dummy eth1:**

```yaml
ansible_eth1:
  ipv4:
    address: "127.0.0.1"
    network: "127.0.0.0"
```

---

## Zusammenfassung wichtiger Variablen

### 🔐 Credentials

| Typ | Variable | Wert | Verwendung |
|-----|----------|------|------------|
| **Proxmox** | `token_secret` | `1eec3f34-...` | API-Zugriff |
| **Oracle DB** | `default_dbpass` | `Oracle123` | Datenbank-Passwort |
| **Oracle GI** | `default_gipass` | `Oracle123` | Grid Infrastructure |
| **OS** | Cloud-Init Password | `Sw1nFlu3` | VM-User ansible |
| **MOS** | `mos_login` / `mos_password` | `mathias.paezolt@...` / `Sw1nFlu3#` | Oracle Support |

---

### 📂 Verzeichnisstruktur

```
/u01/
├── app/
│   ├── oracle/                    # Oracle Base
│   │   └── product/
│   │       └── 19.3.0/
│   │           └── dbhome_1/      # Database Home
│   ├── gridinfra/                 # Grid Infrastructure Base
│   │   └── 19/                    # GI Home
│   └── oraInventory/              # Oracle Inventory
└── stage/                         # Software Staging
    ├── patches/                   # Patch Staging

/u02/
├── oradata/                       # Datenbankdateien
└── fra/                           # Fast Recovery Area
```

---

### 🌐 Netzwerk-Konfiguration

| Parameter | Wert | Beschreibung |
|-----------|------|--------------|
| **Domain** | `mathops.info` | DNS Domain |
| **Subnet** | `192.168.30.0/24` | IP-Netzwerk |
| **Gateway** | `192.168.30.1` | Standard-Gateway |
| **DNS** | `8.8.8.8` | Nameserver (Google DNS) |

**Host-Übersicht:**

| Hostname | IP | Typ | Zweck |
|----------|----|----|-------|
| oracle01 | 192.168.30.71 | Oracle Restart | Oracle Restart Node |
| oracle02 | 192.168.30.72 | Oracle Node | Oracle Node (inaktiv) |
| oracle03 | 192.168.30.81 | Oracle Restart | Oracle Restart Node |
| dataguard01 | 192.168.30.77 | Primary DB | DataGuard Primary |
| dataguard02 | 192.168.30.78 | Standby DB | DataGuard Standby |
| iscsi.mathops.info | - | iSCSI Target | Shared Storage |
| proxmox.mathops.de | - | Hypervisor | VM-Management |

---

### 💿 Oracle Software-Versionen

| Komponente | Version | Patch Level | Dateiname |
|------------|---------|-------------|-----------|
| **Oracle Database** | 19.3.0.0 | 19.25.0.0.241015 (RU) | V982063-01.zip |
| **Grid Infrastructure** | 19.3.0.0 | 19.28.0.0.250715 (RU) | V982068-01.zip |
| **OPatch** | 19.3.0.0 | 12.2.0.1.36+ | p6880880_190000_Linux-x86-64.zip |
| **DB Patch** | - | 37960098 | p37960098_190000_Linux-x86-64.zip |
| **GI Patch** | - | 37957391 | p37957391_190000_Linux-x86-64.zip |

---

### 💾 Storage-Konfiguration

**Filesystem (dataguard Hosts):**

| Mountpoint | LV Name | Size | Filesystem | Zweck |
|------------|---------|------|------------|-------|
| /u01 | lvorabase | 25G | xfs | Oracle Software |
| /u02 | lvoradata | 25G | xfs (reflink, crc) | Daten + FRA |

**ASM Diskgroups (restart Hosts):**

| Diskgroup | Type | Disks | Total Size | Zweck |
|-----------|------|-------|------------|-------|
| crs | EXTERNAL | 1 | ~7.5G | Oracle Restart (Boot) |
| data | EXTERNAL | 4 | ~30G | Datenbankdateien |
| fra | EXTERNAL | 3 | ~22.5G | Fast Recovery Area |

---

### ⚙️ Wichtige Feature-Flags

| Feature | restart Gruppe | dataguard Gruppe |
|---------|---------------|------------------|
| **Cluster-Typ** | STANDALONE (Restart) | - |
| **ASM** | ✅ Aktiviert | ❌ Deaktiviert (FS) |
| **Storage** | ASM (iSCSI) | Filesystem (/u02) |
| **Archivelog** | - | ✅ Primary / ❌ Standby |
| **Flashback** | - | ✅ Primary / ❌ Standby |
| **Hugepages** | 0 (deaktiviert) | 0 (deaktiviert) |
| **Patches** | ❌ GI-Patches off | ✅ DB-Patches on |

---

### 🔧 Konfigurationsprobleme

#### ⚠️ Identifizierte Probleme:

1. **dataguard02 (Standby) - Fehlende DataGuard-Parameter:**
   - ❌ `archivelog: false` (sollte `true` sein)
   - ❌ `db_unique_name` fehlt komplett
   - ❌ `fal_server` fehlt
   - ❌ `fal_client` fehlt
   - ❌ `log_archive_dest_2` fehlt

2. **Secrets nicht verschlüsselt:**
   - ❌ `secrets.yaml` liegt im Klartext vor
   - ✅ Sollte mit Ansible Vault verschlüsselt werden

3. **Vault-Password-File im Repository:**
   - ❌ `vault-password.txt` ist im Repository
   - ✅ Sollte in `.gitignore` und außerhalb des Repos liegen

4. **Hugepages deaktiviert:**
   - ⚠️ `size_in_gb_hugepages: 0` für alle Hosts
   - ✅ Für Produktion sollten 2-4 GB konfiguriert werden

---

## Empfohlene Anpassungen

### 1. DataGuard-Konfiguration korrigieren

**Datei:** `inventory/host_vars/dataguard02/database.yml`

```yaml
# Ändern:
archivelog: true        # statt false
flashback: true         # statt false

# Ergänzen in init_parameters:
- name: db_unique_name
  value: 'ACTIO_STBY'
  scope: both
  state: present
  dbca: false
  
- name: fal_server
  value: 'ACTIO_DB'
  scope: both
  state: present
  dbca: false
  
- name: fal_client
  value: 'ACTIO_STBY_DB'
  scope: both
  state: present
  dbca: false
  
- name: log_archive_dest_2
  value: 'service=ACTIO_DB ASYNC valid_for=(ONLINE_LOGFILES,PRIMARY_ROLE) db_unique_name=ACTIO'
  scope: both
  state: present
  dbca: false
```

---

### 2. Secrets verschlüsseln

```bash
# Secrets verschlüsseln
ansible-vault encrypt inventory/group_vars/all/secrets.yaml

# Vault-Password-File sichern
mv vault-password.txt ~/.ansible/vault-password.txt
chmod 600 ~/.ansible/vault-password.txt

# .gitignore aktualisieren
echo "vault-password.txt" >> .gitignore
echo "*.retry" >> .gitignore
echo "**/*artifact*.json" >> .gitignore
```

---

### 3. Hugepages für Produktion aktivieren

**Datei:** `inventory/group_vars/all/host.yml`

```yaml
# Für Produktionssysteme:
size_in_gb_hugepages: 4  # statt 0

# Für Test-Systeme mit 16GB RAM:
size_in_gb_hugepages: 2
```

---

## Verwendung

### Playbook-Ausführung mit verschlüsselten Secrets:

```bash
# Mit Vault-Password-File
ansible-playbook -i inventory/hosts.yaml playbooks/oracle-os-setup.yml \
  --vault-password-file ~/.ansible/vault-password.txt

# Mit Vault-Password-Prompt
ansible-playbook -i inventory/hosts.yaml playbooks/oracle-os-setup.yml \
  --ask-vault-pass

# Nur für bestimmte Hosts
ansible-playbook -i inventory/hosts.yaml playbooks/oracle-os-setup.yml \
  --limit dataguard01
```

---

**Dokument-Version:** 1.0  
**Stand:** 2025-10-06  
**Autor:** Claude (Ansible Oracle Inventory Analyse)