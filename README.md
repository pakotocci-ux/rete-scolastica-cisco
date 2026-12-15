# Rete scolastica Cisco

Configurazioni Cisco IOS per una rete scolastica segmentata in VLAN, con routing inter-VLAN, DHCP relay, OSPF e liste di controllo degli accessi (ACL).

## Obiettivo

Il progetto separa il traffico di segreteria, laboratori, rete Wi-Fi e server. Lo switch centrale trasporta le VLAN verso il router R1 tramite un trunk 802.1Q; R1 gestisce il routing inter-VLAN e il collegamento seriale con R2. OSPF area 0 distribuisce le rotte tra i due router.

Pagina visiva e interattiva su GitHub Pages: https://pakotocci-ux.github.io/rete-scolastica-cisco/

## Struttura del repository

```text
rete-scolastica-cisco/
├── README.md
├── docs/
│   └── index.md
└── configurazioni/
    ├── switch-core.cfg
    ├── router-r1.cfg
    ├── router-r2.cfg
    └── acl-r1.cfg
```

## Dispositivi

### SW-CORE

Lo switch centrale crea le seguenti VLAN:

| VLAN | Nome | Rete | Gateway su R1 |
|---:|---|---|---|
| 10 | SEGRETERIA | `172.16.1.32/27` | `172.16.1.33` |
| 20 | LAB1 | `172.16.0.192/27` | `172.16.0.193` |
| 30 | LAB2 | `172.16.0.224/27` | `172.16.0.225` |
| 40 | LAB3 | `172.16.1.0/27` | `172.16.1.1` |
| 50 | WIFI | `172.16.0.0/25` | `172.16.0.1` |
| 99 | SERVER | `172.16.1.64/29` | `172.16.1.65` |

L'interfaccia `GigabitEthernet0/1` è configurata come trunk verso R1 e consente il passaggio di tutte le VLAN del progetto. Le porte `FastEthernet0/1-5` appartengono alla VLAN Segreteria, mentre `FastEthernet0/20-24` appartengono alla VLAN Server.

### Router R1

R1 realizza il routing inter-VLAN tramite sottointerfacce 802.1Q su `GigabitEthernet0/0`. Per le VLAN 10, 20, 30, 40 e 50 è configurato il DHCP relay verso il server `172.16.1.66`.

Il collegamento punto-punto con R2 usa la rete `172.16.1.72/30`:

- R1: `172.16.1.73`
- R2: `172.16.1.74`

OSPF processo 1, area 0, annuncia la rete `172.16.0.0/22`. Le sottointerfacce LAN sono passive, così gli aggiornamenti OSPF transitano soltanto sul collegamento verso R2.

### Router R2

R2 gestisce la rete locale `172.16.0.128/26`, con gateway `172.16.0.129`. Il pool DHCP `SUCC` assegna gli indirizzi ai client, escludendo l'intervallo `172.16.0.129-172.16.0.135`, e indica `172.16.1.67` come server DNS.

Anche R2 partecipa a OSPF area 0 e mantiene passiva l'interfaccia LAN.

## ACL

Le ACL sono da applicare su R1:

- `WIFI-NO-SEGR`: impedisce alla rete Wi-Fi `172.16.0.0/25` di raggiungere la rete Segreteria `172.16.1.32/27`; il restante traffico è consentito.
- `LAB-WEB`: consente ai laboratori di raggiungere il server web `172.16.1.68` soltanto tramite HTTP (porta 80) e HTTPS (porta 443); blocca gli altri accessi diretti al server e consente il restante traffico.

## Ordine di applicazione

1. Applicare `configurazioni/switch-core.cfg` sullo switch centrale.
2. Applicare `configurazioni/router-r1.cfg` su R1.
3. Applicare `configurazioni/acl-r1.cfg` su R1.
4. Applicare `configurazioni/router-r2.cfg` su R2.
5. Verificare trunk, indirizzi IP, adiacenza OSPF, assegnazione DHCP e comportamento delle ACL.

## Tecnologie e concetti

- Cisco IOS
- VLAN e trunk IEEE 802.1Q
- Routing inter-VLAN router-on-a-stick
- Subnetting IPv4
- DHCP e DHCP relay (`ip helper-address`)
- OSPF area 0
- ACL estese nominate
- Collegamento seriale punto-punto

> Le configurazioni sono pensate per un ambiente di laboratorio o didattico. Prima dell'uso su apparati reali occorre adattare interfacce, indirizzi IP e politiche di sicurezza alla rete effettiva.

## Copyright e utilizzo

© 2026 Pasquale Tocci. Tutti i diritti riservati. Il codice è pubblicato esclusivamente per consultazione e presentazione del portfolio; copia, modifica, distribuzione e riutilizzo richiedono autorizzazione scritta. Vedi il file LICENSE.
