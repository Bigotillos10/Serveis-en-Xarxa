
# ACTIVITAT: CONSULTES DNS I mDNS

- **Alumne:** Biel Clave Navarro
- **Mòdul:** Serveis en Xarxa
- **Sistema operatiu:** Zorin OS (Linux)

## 1. Introducció

En aquesta pràctica realitzarem diverses consultes DNS des de la terminal de Linux utilitzant les eines `nslookup` i `dig`. Consultarem diferents tipus de registres (`A`, `NS`, `MX`, `SOA`) i comprovarem la diferència entre respostes autoritatives i no autoritatives. També practicarem la resolució de noms locals mitjançant mDNS.

---

## 2. Part pràctica: Consultes DNS

### 2.1. Consulta de la IP de www.xtec.cat

**Comanda executada:**

```bash
nslookup www.xtec.cat
```

**Què comprovem i anàlisi:**

Obtenim l'adreça IP del domini. La resposta és no autoritativa perquè el servidor DNS consultat no és el responsable directe de la zona.

**Captura de pantalla:**

![captura 2.1](/AA2-Comandes-DNS-BCN05/img/captura%202.1.png)

### 2.2. Consulta dels servidors NS de upf.edu amb Google DNS

**Comanda executada:**

```bash
dig @8.8.8.8 upf.edu NS
```

**Què comprovem i anàlisi:**

Consultem al servidor DNS de Google (8.8.8.8) quins són els servidors de noms (NS) de la Universitat Pompeu Fabra. Els resultats apareixen a l'apartat ANSWER SECTION.

**Captura de pantalla:**

![captura 2.2](/AA2-Comandes-DNS-BCN05/img/captura%202.2.png)

### 2.3. Consulta autoritativa de www.upf.edu

**Comanda executada:**

```bash
dig @ns6.upf.edu www.upf.edu A
```

**Què comprovem i anàlisi:**

Consultem directament un servidor DNS autoritatiu de la UPF. Ho comprovem perquè a l'apartat flags apareix el valor `aa` (Authoritative Answer).

**Captura de pantalla:**

![Captura 2.3](/AA2-Comandes-DNS-BCN05/img/captura%202.3.png)

### 2.4. Consulta dels servidors de correu de upf.edu

**Comanda executada:**

```bash
nslookup -type=mx upf.edu
```

**Què comprovem i anàlisi:**

Consultem els registres MX, que indiquen quins servidors gestionen el correu electrònic del domini i quina prioritat té cadascun.

**Captura de pantalla:**

![captura 2.4](/AA2-Comandes-DNS-BCN05/img/captura%202.4.png)

### 2.5. Consulta de escolapia.cat amb el servidor DNS de la UPF

**Comanda executada:**

```bash
dig @dns2.nominalia.com escolapia.cat A
```

**Què comprovem i anàlisi:**

Intentem consultar un domini extern utilitzant el servidor DNS de la UPF. Si té la recursivitat desactivada, pot rebutjar la consulta amb l'estat `REFUSED`.

**Captura de pantalla:**

![captura 2.5](/AA2-Comandes-DNS-BCN05/img/captura%202.5.png)

### 2.6. Consulta del registre SOA de escolapia.cat

**Comanda executada:**

```bash
dig escolapia.cat SOA
```

**Què comprovem i anàlisi:**

Consultem el registre SOA, que mostra informació administrativa del domini, com el servidor DNS principal, el correu de l'administrador, el número de sèrie i els temps de sincronització.

**Captura de pantalla:**

![captura 2.6](/AA2-Comandes-DNS-BCN05/img/captura%202.6.png)

---

## 3. Part pràctica: Resolució mDNS

### 3.1. Preparació i identificació de les màquines virtuals

Amb dues màquines virtuals Linux connectades a la mateixa xarxa local, comprovem el nom de la primera màquina amb la comanda:

```bash
hostname
```

**Què comprovem i anàlisi:**

Identifiquem el nom de l'equip que utilitzarem per fer la consulta mDNS des de l'altra màquina virtual.

**Captura de pantalla:**

![captura 3.1](/AA2-Comandes-DNS-BCN05/img/captura%203.1.png)

### 3.2. Consulta mDNS entre les dues màquines

**Comanda executada (des de la segona màquina):**

```bash
resolve-dnsname biel-VirtualBox.local
```

**Què comprovem i anàlisi:**

Utilitzem `resolve-dnsname` per consultar el servei de resolució de noms de Linux. La comanda retorna l'adreça IP local de l'altra màquina virtual mitjançant mDNS, sense necessitat d'un servidor DNS centralitzat.

**Captura de pantalla:**

![captura 3.2](/AA2-Comandes-DNS-BCN05/img/captura%203.2.png)

---

## 4. Conclusions

En aquesta activitat hem practicat diferents consultes DNS a Linux utilitzant `nslookup` i `dig`. Hem après a consultar registres A, NS, MX i SOA, i a diferenciar les respostes autoritatives de les no autoritatives.

També hem comprovat el funcionament de mDNS amb `getent hosts`, que permet resoldre els noms dels equips dins d'una xarxa local.
