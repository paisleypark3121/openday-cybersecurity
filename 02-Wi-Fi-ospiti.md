# Caso 02 — Wi-Fi ospiti e rete cablata

[Scarica il progetto Packet Tracer](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/02-Wi-Fi-ospiti.pkt)

Il secondo scenario riprende il problema del Caso 01 in una rete con due tipi di collegamento. Il portatile usa il Wi-Fi degli ospiti e il PC Laboratorio usa Ethernet. Il portale dell’open day è accessibile agli ospiti. La pagina del laboratorio è riservata al personale.

![Portatile Wi-Fi, PC cablato, portale pubblico e server interno](02-schema-wifi-ospiti.png)

## Connessione al Wi-Fi

L’access point trasmette il nome della rete, detto **SSID**, e inoltra allo switch le richieste del portatile. In **Desktop → PC Wireless → Connect**, selezionare `OPEN-DAY-OSPITI` e premere **Connect**. Se richiesta, la password WPA2 del laboratorio è `OpenDay-2026!`. Se il portatile è già associato, il nome della rete è visibile nelle informazioni sulla connessione. [Esercizio Cisco sulla connessione Wi-Fi](https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/8f653ec5-66c7-5ac7-80be-f6a3baaf4fb0/en-US/assets/13.1.10-packet-tracer---configure-a-wireless-network.pdf_en-US_dc358167-fdad-4b69-a8c5-ee3bd7ea5909.pdf)

Il router assegna via **DHCP** l’indirizzo IP, il gateway e l’indirizzo del server DNS. In **Desktop → IP Configuration**, il portatile deve avere un indirizzo `192.168.10.x`, gateway `192.168.10.1` e DNS `192.168.10.20`. Il PC Laboratorio dispone di un indirizzo statico e usa lo stesso DNS.

## Risoluzione dei nomi e richiesta web

Il **DNS**, attivo sul portale, traduce `openday.scuola.test` in `192.168.10.20` e `laboratorio.scuola.test` in `192.168.30.10`. Dal portatile, aprire **Desktop → Web Browser** e visitare `http://openday.scuola.test/` e `http://laboratorio.scuola.test/`. Nella configurazione iniziale si aprono entrambe le pagine.

Portatile e portale condividono la stessa sottorete. Il server interno si trova in una sottorete diversa, quindi la richiesta per la pagina riservata attraversa il router. In **Simulation**, i filtri **DNS**, **TCP** e **HTTP** permettono di seguire la risoluzione del nome e la successiva richiesta web.

## Filtro sul router

Tornare in **Realtime**. Aprire la **CLI** di **R-OPENDAY** e digitare `enable` se il prompt termina con `>`. Dal prompt `R-OPENDAY#`, applicare la stessa lista del Caso 01:

```text
configure terminal
ip access-list extended OSPITI-IN
 deny ip any host 192.168.30.10
 permit ip any any
exit
interface GigabitEthernet0/0
 ip access-group OSPITI-IN in
end
```

La lista blocca all’ingresso della rete ospiti il traffico diretto al server interno. Il portale pubblico e il DNS rimangono raggiungibili. Il PC Laboratorio accede al server attraverso un’altra porta del router.

| Prova | Prima del filtro | Dopo il filtro |
| --- | --- | --- |
| Portatile ospite → `openday.scuola.test` | La pagina si apre | La pagina si apre |
| Portatile ospite → `laboratorio.scuola.test` | La pagina si apre | Il nome si risolve e la richiesta web viene bloccata |
| PC Laboratorio → `laboratorio.scuola.test` | La pagina si apre | La pagina si apre |

## Topologia e configurazione di base

Per ricreare la topologia partire da un progetto nuovo in **Logical**. Inserire un router **2911**, uno switch **2960**, un **AccessPoint-PT**, un **Laptop-PT**, un **PC-PT** e due **Server-PT**.

| Partenza | Destinazione | Collegamento |
| --- | --- | --- |
| Portatile ospite | Access point | Wi-Fi `OPEN-DAY-OSPITI` |
| Access point `Port 0` | Switch `Fa0/1` | Ethernet |
| Portale open day `FastEthernet0` | Switch `Fa0/2` | Ethernet |
| Switch `Gi0/1` | Router `Gi0/0` | Ethernet |
| PC laboratorio `FastEthernet0` | Router `Gi0/1` | Ethernet |
| Server interno `FastEthernet0` | Router `Gi0/2` | Ethernet |

Per i collegamenti Ethernet usare **Automatically Choose Connection Type**. Sul portatile, in **Physical**, spegnere il dispositivo, sostituire il modulo Ethernet con **WPC300N** e riaccenderlo. Nell’access point, in **Config → Port 1**, lasciare la radio attiva e impostare SSID `OPEN-DAY-OSPITI`, **WPA2-PSK**, **AES** se selezionabile e la password `OpenDay-2026!`. [Cisco — Configurazione della sicurezza Wi-Fi](https://contenthub.netacad.com/legacy/I2IoT/2.0/en/course/files/5.1.2.6%20Packet%20Tracer%20-%20Configure%20Wireless%20Security.pdf)

Configurare gli indirizzi in **Desktop → IP Configuration**. La maschera per gli indirizzi statici è `255.255.255.0`.

| Dispositivo | Indirizzo | Gateway | DNS |
| --- | --- | --- | --- |
| Portatile ospite | DHCP | Assegnato dal router | Assegnato dal router |
| Portale open day e server DNS | `192.168.10.20` | `192.168.10.1` | — |
| PC laboratorio | `192.168.20.10` | `192.168.20.1` | `192.168.10.20` |
| Server interno | `192.168.30.10` | `192.168.30.1` | — |

Su entrambi i server aprire **Services → HTTP**, attivare **HTTP** e modificare `index.html`. Sul portale scrivere `<h1>Benvenuti all’open day</h1>`. Sul server interno scrivere `<h1>Area riservata del laboratorio</h1><p>Riservato al personale</p>`.

Sul **Portale open day** aprite **Services → DNS** e impostare il servizio su **On**. Aggiungere ciascuna voce con **Type → A Record** e premere **Add**. Usare solo il nome nel campo **Name**. I nomi `.test` sono riservati alle prove. [Guida Cisco ai servizi del server](https://tutorials.ptnetacad.net/help/default/config_servers.htm) · [IANA — Dominio .test](https://www.iana.org/domains/root/db/test)

| Name | Address |
| --- | --- |
| `openday.scuola.test` | `192.168.10.20` |
| `laboratorio.scuola.test` | `192.168.30.10` |

Nella CLI del router rispondere `no` se compare la configurazione iniziale. Dal prompt `Router>` inserire i comandi, una riga alla volta.

```text
enable
configure terminal
hostname R-OPENDAY
interface GigabitEthernet0/0
 description RETE OSPITI
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 description RETE LABORATORIO
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 description SERVER INTERNO
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.29
ip dhcp pool OSPITI
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.20
exit
end
```

Se il DNS è stato aggiunto dopo la connessione del portatile, rinnovare il DHCP e controllare il campo **DNS Server**. Salvare la topologia iniziale con **File → Save As** prima di applicare il filtro.
