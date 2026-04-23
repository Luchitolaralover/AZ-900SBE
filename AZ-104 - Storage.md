---
title: "AZ-104 - Storage"
date: 2026-04-23
tags:
  - az-104
  - domain-2
  - storage
  - blob
  - files
  - backup
status: not-started
weight: 15-20%
difficulty: high
aliases:
  - Azure Storage
  - Storage Accounts
---

# Storage (15-20%)

> [!info] Dominio 2 del AZ-104
> Storage accounts, blob storage, Azure Files, backup strategies y data transfer.

## 1. Storage Accounts

### Tipos de Storage Accounts

| Type | Performance | Redundancy | Use Case |
|------|-------------|------------|----------|
| **Standard General-purpose v2** | Standard HDD | LRS, ZRS, GRS, RA-GRS | Escenarios generales |
| **Premium Block Blobs** | SSD | LRS, ZRS | High transaction rates |
| **Premium File Shares** | SSD | LRS, ZRS | Enterprise file shares |
| **Premium Page Blobs** | SSD | LRS | VMs disks |

> [!example] Crear Storage Account
> ```bash
> az storage account create \
>   --name mystorageacct \
>   --resource-group myRG \
>   --location eastus \
>   --sku Standard_LRS \
>   --kind StorageV2
> ```

### Redundancy Options

#### Local Redundant Storage (LRS)
- 3 copias en **un solo datacenter**
- 99.999999999% (11 9's) durability
- Más económico
- ⚠️ Vulnerable a datacenter failure

#### Zone-Redundant Storage (ZRS)
- 3 copias en **3 availability zones**
- 99.9999999999% (12 9's) durability
- Protección contra zona failure

#### Geo-Redundant Storage (GRS)
- 3 copias local + 3 copias en **región secundaria**
- 99.99999999999999% (16 9's) durability
- Secondary region solo accesible en failover

#### Read-Access Geo-Redundant Storage (RA-GRS)
- GRS + **lectura** en región secundaria
- Mismo durability que GRS
- Útil para read-heavy workloads globales

```mermaid
graph LR
    A[LRS] -->|+Zones| B[ZRS]
    A -->|+Geo| C[GRS]
    C -->|+Read| D[RA-GRS]
    B -->|+Geo| E[GZRS]
    E -->|+Read| F[RA-GZRS]
    
    style A fill:#6c757d
    style B fill:#007bff
    style C fill:#28a745
    style D fill:#17a2b8
```

## 2. Blob Storage

### Blob Types

#### Block Blobs
- Archivos de texto/binarios
- Hasta **190.7 TB**
- Ideal para: imágenes, videos, documentos

#### Append Blobs
- Optimizado para **append operations**
- Ideal para: logs, streaming data

#### Page Blobs
- Random access writes
- Hasta **8 TB**
- Ideal para: **VHD disks** para VMs

### Access Tiers

| Tier | Latency | Storage Cost | Access Cost | Use Case |
|------|---------|--------------|-------------|----------|
| **Hot** | ms | 💰💰💰 | 💰 | Acceso frecuente |
| **Cool** | ms | 💰💰 | 💰💰 | Backup mensual, <30 días |
| **Cold** | ms | 💰 | 💰💰💰 | Archival, >90 días |
| **Archive** | hours | 💲 | 💰💰💰💰 | Long-term, >180 días |

> [!tip] Lifecycle Management
> Automatiza movimiento entre tiers con policies basadas en edad.

#### Lifecycle Policy Example
```json
{
  "rules": [{
    "name": "MoveToCool",
    "type": "Lifecycle",
    "definition": {
      "filters": {
        "blobTypes": ["blockBlob"],
        "prefixMatch": ["logs/"]
      },
      "actions": {
        "baseBlob": {
          "tierToCool": {
            "daysAfterModificationGreaterThan": 30
          },
          "tierToArchive": {
            "daysAfterModificationGreaterThan": 90
          },
          "delete": {
            "daysAfterModificationGreaterThan": 365
          }
        }
      }
    }
  }]
}
```

### Blob Security

#### Shared Access Signatures (SAS)
- **Account SAS**: Acceso a múltiples servicios
- **Service SAS**: Acceso a servicio específico (blob, file, queue, table)
- **User delegation SAS**: Secured con Entra ID credentials

> [!example] Generar SAS Token
> ```bash
> az storage blob generate-sas \
>   --account-name mystorageacct \
>   --container-name mycontainer \
>   --name myblob.txt \
>   --permissions r \
>   --expiry 2026-12-31T23:59:00Z
> ```

#### Access Policies
- **Private**: Sin acceso anónimo
- **Blob**: Acceso anónimo a blobs
- **Container**: Acceso anónimo a container y blobs

## 3. Azure Files

### Características
- **SMB protocol** (445 port)
- **NFS protocol** (Premium only)
- Montable en Windows, Linux, macOS
- Hasta **100 TiB** por share

### Azure File Sync
Sincroniza on-premises file servers con Azure Files.

```mermaid
graph LR
    A[On-Prem Server] -->|Sync| B[Azure File Sync]
    B --> C[Azure Files]
    D[Branch Office] -->|Mount| C
    E[Remote Users] -->|Mount| C
    
    style B fill:#007bff,stroke:#0056b3,color:#fff
    style C fill:#28a745,stroke:#1e7e34,color:#fff
```

**Beneficios:**
- **Cloud tiering**: Archivos menos usados se mueven a cloud
- **Multi-site sync**: Varios servers sincronizados
- **Disaster recovery**: Backup automático

> [!example] Mount Azure File Share (Windows)
> ```powershell
> $connectTestResult = Test-NetConnection -ComputerName mystorageacct.file.core.windows.net -Port 445
> 
> New-PSDrive -Name Z -PSProvider FileSystem `
>   -Root "\\mystorageacct.file.core.windows.net\myshare" `
>   -Persist
> ```

## 4. Data Transfer Solutions

### AzCopy
CLI tool para copiar blobs/files.

```bash
# Upload file
azcopy copy "C:\local\file.txt" "https://mystorageacct.blob.core.windows.net/container/file.txt?[SAS]"

# Sync directory
azcopy sync "C:\local\folder" "https://mystorageacct.blob.core.windows.net/container?[SAS]" --recursive
```

### Azure Storage Explorer
GUI tool para gestionar storage accounts.

### Azure Data Box
Dispositivo físico para transferir **datos masivos** offline.

| Data Box | Capacity | Use Case |
|----------|----------|----------|
| **Data Box** | 80 TB | Migrate entire datacenter |
| **Data Box Disk** | 8 TB per disk | Small datasets |
| **Data Box Heavy** | 1 PB | Large-scale migration |

## 5. Azure Backup

### Recovery Services Vault
Contenedor para backups de VMs, files, SQL, etc.

#### VM Backup Policies
```yaml
Policy Name: DailyBackup
Schedule:
  - Frequency: Daily
  - Time: 2:00 AM UTC
Retention:
  - Daily: 7 days
  - Weekly: 4 weeks
  - Monthly: 12 months
  - Yearly: 5 years
```

> [!example] Enable VM Backup
> ```bash
> az backup protection enable-for-vm \
>   --resource-group myRG \
>   --vault-name myVault \
>   --vm myVM \
>   --policy-name DailyBackup
> ```

### Backup Options

| Type | RPO | RTO | Cost |
|------|-----|-----|------|
| **Azure Backup** | 24h | Hours | 💰💰 |
| **Azure Site Recovery** | 5min | Minutes | 💰💰💰 |
| **Snapshots** | Manual | Seconds | 💰 |

### Soft Delete
- Backups eliminados se retienen **14 días** por defecto
- Protección contra eliminación accidental

## 6. Storage Management

### Storage Account Keys
- 2 access keys (key1, key2)
- **Rotación**: Regenerar keys sin downtime

```bash
# Rotate key
az storage account keys renew \
  --account-name mystorageacct \
  --key key1
```

> [!warning] Security Best Practice
> Usa **Managed Identities** o **SAS tokens** en vez de storage keys cuando sea posible.

### Networking

#### Firewall Rules
```bash
# Allow specific IP
az storage account network-rule add \
  --account-name mystorageacct \
  --ip-address 203.0.113.5
```

#### Service Endpoints
- Acceso desde VNet sin IP pública
- Tráfico permanece en Azure backbone

#### Private Endpoints
- Asigna **private IP** al storage account
- Acceso desde on-premises via VPN/ExpressRoute

## Labs Prácticos

### Lab 1: Storage Account Configuration
1. Crear storage account con ZRS
2. Crear blob container con Hot tier
3. Upload file con AzCopy
4. Configurar lifecycle policy

### Lab 2: Azure Files
1. Crear Azure File Share
2. Montar en Windows y Linux
3. Configurar File Sync

### Lab 3: Backup y Recovery
1. Crear Recovery Services Vault
2. Configurar VM backup policy
3. Realizar backup manual
4. Restore file desde backup

## Comandos Esenciales

### Azure CLI
```bash
# Storage Account
az storage account create --name mysa --sku Standard_LRS
az storage account list --resource-group myRG
az storage account keys list --account-name mysa

# Blob
az storage container create --name mycontainer --account-name mysa
az storage blob upload --file file.txt --container mycontainer --account-name mysa

# Azure Files
az storage share create --name myshare --account-name mysa
az storage file upload --share-name myshare --source file.txt
```

### PowerShell
```powershell
# Storage Account
New-AzStorageAccount -ResourceGroupName myRG -Name mysa -SkuName Standard_LRS -Location eastus
Get-AzStorageAccount -ResourceGroupName myRG

# Blob
New-AzStorageContainer -Name mycontainer -Context $ctx
Set-AzStorageBlobContent -File "file.txt" -Container mycontainer -Context $ctx
```

## Preguntas de Examen Comunes

> [!question] Escenario 1
> Necesitas 99.9999999999% durability y acceso read en región secundaria.
> **Solución**: RA-GRS storage account.

> [!question] Escenario 2
> Archivos >180 días necesitan moverse a tier más económico.
> **Solución**: Lifecycle policy con Archive tier.

> [!question] Escenario 3
> App necesita acceso temporal a blob sin exponer storage key.
> **Solución**: User delegation SAS con expiration.

## Checklist de Estudio

- [ ] Crear storage accounts con diferentes SKUs
- [ ] Configurar redundancy options
- [ ] Upload/download blobs con AzCopy
- [ ] Implementar lifecycle policies
- [ ] Generar SAS tokens
- [ ] Montar Azure File Share
- [ ] Configurar Azure File Sync
- [ ] Setup VM backup con Recovery Services Vault
- [ ] Configurar storage firewall y private endpoints

---

**Siguiente dominio**: [[AZ-104 - Compute]]
**Dominio anterior**: [[AZ-104 - Identity and Governance]]
