# Implementació i Administració de Servei DNS amb BIND9

* **Domini:** `serveis05.test` (`nsl.serveis05.test`)
* **Servidor DNS Primari:** `192.168.2.5/24`
* **Secundari autoritzat:** `192.168.2.16` | **Primari `waytoit.test`:** `192.168.2.254`
* **Client Ubuntu Desktop (`bcn05`):** `192.168.2.246/24`

---

## Bloc 1. Preparar Ubuntu Server

### 1.1 Identitat i interfícies de xarxa
Assignem el nom `nsl` (`nsl.serveis05.test` a `/etc/hosts`) i comprovem la interfície activa (`enp0s3`).

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts
hostname
hostname -f
ip -br address
ip route
```

```text
# /etc/hosts
127.0.0.1 localhost
127.0.1.1 nsl.serveis05.test nsl
```

![Captura 1 - Identitat i interfícies](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20192032.png)


---

### 1.2 IP estàtica i DNS local
Configurem la IP estàtica `192.168.2.5/24` amb Netplan (primer amb `8.8.8.8` i un cop actiu BIND9 apuntant a `192.168.2.5`).

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
sudo netplan generate && sudo netplan apply
ip -br -4 addr show enp0s3
ip -4 route get 8.8.8.8
dig @8.8.8.8 google.com A +time=3 +tries=1
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.5/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 192.168.2.5
```

![Captura 2 - Configuració Netplan](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20192214.png)
![Captura 3 - Validació Netplan i connectivitat](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20193923.png)



---

## Bloc 2. Instal·lar i protegir BIND9

### 2.1 Instal·lació
Instal·lem el servidor BIND9 i les eines de diagnosi.

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

![Captura 4 - Instal·lació de BIND9](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20192431.png)

> **Conclusió:** Paquets `bind9`, `bind9-utils` i `bind9-dnsutils` instal·lats sense errors.

---

### 2.2 Seguretat i reenviador absolut
Restringim les consultes i la recursió a la xarxa local (`192.168.2.0/24`) i configurem `8.8.8.8` com a reenviador absolut.

```bash
sudo nano /etc/bind/named.conf.options
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
```

```bind
acl "xarxa_local" {
    127.0.0.1;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.5; };
    forwarders { 8.8.8.8; };
    forward only;
};
```

![Captura 5 - Configuració named.conf.options](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20192702.png)
![Captura 6 - Estat del servei bind9](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20192957.png)


---

## Bloc 3. Crear les zones directa i inversa

### 3.1 Declarar les zones
Creem el directori `/etc/bind/zones` i declarem la zona directa i inversa a `named.conf.local` autoritzant el secundari `192.168.2.16`.

```bash
sudo mkdir -p /etc/bind/zones
sudo nano /etc/bind/named.conf.local
```

```bind
zone "serveis05.test" {
    type primary;
    file "/etc/bind/zones/db.serveis05.test";
    allow-transfer { 192.168.2.16; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.16; };
    notify yes;
};
```

![Captura 7 - Directori zones](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20194100.png)
![Captura 8 - Declaració a named.conf.local](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-03%20200203.png)


---

### 3.2 i 3.3 Fitxers de zona directa i inversa
Definim els registres `SOA`, `NS`, `A`, `CNAME` i `PTR` del domini.

```bind
; /etc/bind/zones/db.serveis05.test
$TTL 604800
@   IN  SOA nsl.serveis05.test. admin.serveis05.test. (
        2026113001 ; serial
        3600       ; refresh
        900        ; retry
        2419200    ; expire
        86400 )    ; negative cache TTL

@       IN  NS      nsl.serveis05.test.
nsl     IN  A       192.168.2.5
gw      IN  A       192.168.2.254
client  IN  A       192.168.2.246
server  IN  CNAME   nsl.serveis05.test.
```

```bind
; /etc/bind/zones/db.192.168.2
$TTL 604800
@   IN  SOA nsl.serveis05.test. admin.serveis05.test. (
        2026113001
        3600
        900
        2419200
        86400 )

@       IN  NS      nsl.serveis05.test.
5       IN  PTR     nsl.serveis05.test.
254     IN  PTR     gw.serveis05.test.
246     IN  PTR     client.serveis05.test.
```

![Captura 9 - Fitxer de zona directa](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20174903.png)
![Captura 10 - Fitxer de zona inversa](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20175029.png)


---

### 3.4 Validació i proves
Validem la configuració i comprovem la resolució amb `dig`.

```bash
sudo named-checkconf
sudo named-checkzone serveis05.test /etc/bind/db.serveis05.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/192.168.2
sudo systemctl restart bind9
sudo systemctl status bind9
dig @192.168.2.5 nsl.serveis05.test A
dig @192.168.2.5 server.serveis05.test A
dig @192.168.2.5 gw.serveis05.test A
dig @192.168.2.5 -x 192.168.2.5
```

![Captura 11 - Validació named-checkzone](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20175256.png)
![Captura 12 - Estat de bind9](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20175642.png)
![Captura 13 - Consultes dig nsl i server](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20180045.png)
![Captura 14 - Consultes dig gw i inversa](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20180124.png)


---

## Bloc 4. Zona secundària i transferències

### 4.1 Secundari de `waytoit.test`
Configurem `192.168.2.5` (secundari) per replicar `waytoit.test` des de `192.168.2.254` (primari).

```bash
sudo nano /etc/bind/named.conf.waytoit.test
sudo rndc refresh waytoit.test
sudo journalctl -u bind9 -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA
```

```bind
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};
```

![Captura 15 - Zona secundària waytoit.test](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20184256.png)
![Captura 16 - Comanda rndc refresh](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20185014.png)
![Captura 17 - Consulta SOA waytoit.test](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20185056.png)



---

### 4.2 Transferència de `serveis05.test` al secundari
Comprovem els registres `SOA` i `NS` de la nostra zona primària (`192.168.2.5`) autoritzada cap al secundari `192.168.2.16`.

```bash
dig @192.168.2.5 serveis05.test SOA
dig @192.168.2.5 serveis05.test NS
```

![Captura 18 - Consulta SOA serveis05.test](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20190229.png)
![Captura 19 - Consulta NS serveis05.test](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20190242.png)



---

## Bloc 5. Reenviador condicional

Configurem el reenviament condicional de `escolapia.cat` cap a `81.88.57.102` i en comprovem la resolució.

```bash
sudo nano /etc/bind/named.conf.pia
sudo named-checkconf
sudo systemctl restart bind9
dig @192.168.2.5 escolapia.cat NS
```

```bind
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

![Captura 20 - Reenviador condicional escolapia.cat](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20190406.png)
![Captura 21 - Consulta NS escolapia.cat](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20190459.png)



---

## Bloc 6. Client Ubuntu Desktop

Configurem el client (`192.168.2.246/24`, gateway `192.168.2.1`, DNS `192.168.2.5`) i provem la consulta al servidor.

```bash
nmtui
ip address
dig @192.168.2.5 nsl.serveis05.test A
```

![Captura 22 - Configuració IPv4 client](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20174638.jpg)
![Captura 23 - Interfícies client](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20174737.png)
![Captura 24 - Consulta dig des del client](/RA02/UD3/AA3%20·%20Desplegament%20d'un%20servidor%20Linux%20DNS%20amb%20BIND9-Bcn05/img/Captura%20de%20pantalla%202026-12-04%20193021.png)


---

## Fonts consultades i Declaració d'ús d'IA

* **Fonts:** Documentació oficial d'ISC BIND 9 (`bind9.readthedocs.io`), Ubuntu Server Docs (`ubuntu.com/server/docs`) i guia de pràctiques.
* **Ús d'IA:** S'ha utilitzat **Google Gemini** per estructurar i redactar aquest `README.md` en Markdown i diagnosticar els errors de càrrega de zones. Totes les comandes, configuracions i les 24 captures són pròpies del laboratori.