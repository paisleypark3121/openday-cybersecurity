# Caso 02 — Come ci si collega al Wi-Fi degli ospiti?

**[Scaricate direttamente `02-Wi-Fi-ospiti.pkt`](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/02-Wi-Fi-ospiti.pkt).** Aprite il file in Packet Tracer in modalità **Realtime**. Il progetto contiene già i dispositivi, il Wi-Fi, il DHCP, il DNS e le due pagine web. Il filtro è il passaggio da fare dal vivo.

![Il portatile ospite si collega via Wi-Fi all’access point. Il PC del laboratorio è collegato via cavo. Il router controlla l’accesso alla pagina riservata.](02-schema-wifi-ospiti.png)

## Cosa mostrano gli studenti

1. **Entrare nel Wi-Fi.** Sul portatile, aprite **Desktop → PC Wireless → Connect**. Mostrate `OPEN-DAY-OSPITI` nell’elenco delle reti. Se volete mostrare la connessione da zero e il portatile è già associato, disconnettetelo prima. Selezionate la rete, premete **Connect** e, quando richiesto, inserite `OpenDay-2026!`, la password fittizia del laboratorio. Aprite **Desktop → IP Configuration**, selezionate **DHCP** se necessario e verificate che arrivi un indirizzo `192.168.10.x`. Sul PC del laboratorio indicate il cavo Ethernet. [Esercizio Cisco sulla connessione Wi-Fi](https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/8f653ec5-66c7-5ac7-80be-f6a3baaf4fb0/en-US/assets/13.1.10-packet-tracer---configure-a-wireless-network.pdf_en-US_dc358167-fdad-4b69-a8c5-ee3bd7ea5909.pdf)
2. **Mostrare il problema.** Dal portatile aprite `http://openday.scuola.test/`, poi `http://laboratorio.scuola.test/`. Il DNS traduce i due nomi nei rispettivi indirizzi. Nel caso iniziale si apre anche **Area riservata del laboratorio**.
3. **Applicare il filtro dal vivo.** Dal router applicate i comandi della sezione finale. Riprovate ad aprire le pagine e mostrate che il Wi-Fi degli ospiti funziona ancora.

| Prova | Prima del filtro | Dopo il filtro |
| --- | --- | --- |
| Portatile ospite → `openday.scuola.test` | Si apre | Si apre |
| Portatile ospite → `laboratorio.scuola.test` | Si apre | Il nome si risolve, la pagina è bloccata |
| PC del laboratorio → `laboratorio.scuola.test` | Si apre | Si apre |

Battuta per introdurre il filtro. «La password permette all’ospite di entrare nel Wi-Fi. Ora decidiamo a quali pagine della scuola può arrivare.»

## Ricostruire la simulazione in Packet Tracer

Create una topologia nuova in **Logical**. Inserite un router **2911**, uno switch **2960**, un **AccessPoint-PT**, un **Laptop-PT**, un **PC-PT** e due **Server-PT**.

| Partenza | Destinazione | Collegamento |
| --- | --- | --- |
| Portatile ospite | Access point | Wi-Fi `OPEN-DAY-OSPITI` |
| Access point `Port 0` | Switch `Fa0/1` | Ethernet |
| Portale open day `FastEthernet0` | Switch `Fa0/2` | Ethernet |
| Switch `Gi0/1` | Router `Gi0/0` | Ethernet |
| PC laboratorio `FastEthernet0` | Router `Gi0/1` | Ethernet |
| Server interno `FastEthernet0` | Router `Gi0/2` | Ethernet |

Per i collegamenti Ethernet potete usare **Automatically Choose Connection Type**. Sul portatile, in **Physical**, spegnete il dispositivo, sostituite il modulo Ethernet con **WPC300N** e riaccendetelo. Nell’access point, in **Config → Port 1**, lasciate la radio attiva e impostate SSID `OPEN-DAY-OSPITI`, **WPA2-PSK**, **AES** se selezionabile e la password `OpenDay-2026!`. [Cisco — Configurazione della sicurezza Wi-Fi](https://contenthub.netacad.com/legacy/I2IoT/2.0/en/course/files/5.1.2.6%20Packet%20Tracer%20-%20Configure%20Wireless%20Security.pdf)

Configurate gli indirizzi in **Desktop → IP Configuration**. La maschera per gli indirizzi statici è `255.255.255.0`.

| Dispositivo | Indirizzo | Gateway | DNS |
| --- | --- | --- | --- |
| Portatile ospite | DHCP | Assegnato dal router | Assegnato dal router |
| Portale open day e server DNS | `192.168.10.20` | `192.168.10.1` | — |
| PC laboratorio | `192.168.20.10` | `192.168.20.1` | `192.168.10.20` |
| Server interno | `192.168.30.10` | `192.168.30.1` | — |

Su entrambi i server aprite **Services → HTTP**, attivate **HTTP** e modificate `index.html`. Sul portale scrivete `<h1>Benvenuti all’open day</h1>`. Sul server interno scrivete `<h1>Area riservata del laboratorio</h1><p>Riservato al personale</p>`.

Sul **Portale open day** aprite **Services → DNS** e impostate il servizio su **On**. Aggiungete ciascuna voce con **Type → A Record** e premete **Add**. Usate solo il nome nel campo **Name**. I nomi `.test` sono riservati alle prove. [Guida Cisco ai servizi del server](https://tutorials.ptnetacad.net/help/default/config_servers.htm) · [IANA — Dominio .test](https://www.iana.org/domains/root/db/test)

| Name | Address |
| --- | --- |
| `openday.scuola.test` | `192.168.10.20` |
| `laboratorio.scuola.test` | `192.168.30.10` |

Nella CLI del router rispondete `no` se compare la configurazione iniziale. Dal prompt `Router>` inserite i comandi, una riga alla volta.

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

Fate una prova generale con i risultati in tabella. Se avevate già collegato il portatile prima di aggiungere il DNS, rinnovate il DHCP e controllate che il campo **DNS Server** mostri `192.168.10.20`. Per mostrare la risoluzione dei nomi durante la demo, in modalità **Simulation** potete attivare il filtro **DNS** e seguire la richiesta al portale prima della richiesta web. Quando il caso iniziale funziona, salvate il progetto con **File → Save As** come `02-Wi-Fi-ospiti.pkt`, poi chiudetelo e riapritelo per verificare il salvataggio. Prima dell’open day lasciate il portatile da collegare e conservate il file iniziale privo del filtro.

## Filtro da applicare dal vivo

Dal prompt `R-OPENDAY#` inserite la regola sul traffico che entra dalla rete ospiti.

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

Dopo la dimostrazione, chiudete senza salvare e riaprite il caso iniziale per il gruppo successivo.
