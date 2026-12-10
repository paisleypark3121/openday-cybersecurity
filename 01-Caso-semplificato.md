# Caso 01 — Rete semplificata

[Scarica il progetto Packet Tracer](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/01-Caso.pkt)

Due PC cablati appartengono a reti diverse e usano lo stesso router per raggiungere il server interno. Il **PC Ospite** rappresenta la rete degli ospiti. Nella configurazione iniziale il router inoltra le richieste di entrambi i PC.

![Percorsi dal PC Ospite e dal PC Laboratorio al server interno](scenario-rete-ospiti.png)

## Richiesta iniziale

In modalità **Realtime**, aprire **Desktop → Web Browser** su ciascun PC e visitare `http://192.168.30.10/`. La pagina **Area riservata del laboratorio** si apre da entrambe le reti. L’accesso dal PC Ospite è quello da bloccare.

In **Simulation**, lasciare visibili **TCP** e **HTTP** in **Edit Filters** e avviare una nuova richiesta dal PC Ospite. Usare **Capture/Forward** per seguire il traffico. La richiesta dell’ospite entra nel router da `GigabitEthernet0/0` e prosegue verso il server. [Guida Cisco alla modalità Simulation](https://tutorials.ptnetacad.net/help/default/mode_simulation.htm)

## Filtro sul router

Tornare in **Realtime** e aprire la **CLI** di **R-OPENDAY**. Se il prompt termina con `>`, digitare `enable`. Dal prompt `R-OPENDAY#`, configurare la lista:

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

La prima regola scarta le richieste IPv4 dirette al server interno che entrano dalla porta degli ospiti. La seconda consente le altre destinazioni. La parola `in` applica la lista in ingresso su `GigabitEthernet0/0`. La richiesta del PC Laboratorio entra da `GigabitEthernet0/1` e continua a raggiungere il server. [Guida Cisco alle liste di controllo degli accessi](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)

## Risultati attesi

Ripetere le richieste aprendo una nuova finestra del browser su ciascun PC.

| Origine | Prima del filtro | Dopo il filtro |
| --- | --- | --- |
| PC Ospite | La pagina riservata si apre | La richiesta al server viene bloccata |
| PC Laboratorio | La pagina riservata si apre | La pagina riservata continua ad aprirsi |

## Topologia e configurazione di base

Per ricreare la rete, inserire un router **2911**, due **PC-PT** e un **Server-PT**. Collegare `FastEthernet0` di ciascun dispositivo alla porta del router indicata nella tabella. In **Desktop → IP Configuration** impostare gli indirizzi con maschera `255.255.255.0`.

| Dispositivo | Porta del router | Indirizzo | Gateway |
| --- | --- | --- | --- |
| PC Ospite | `GigabitEthernet0/0` | `192.168.10.10` | `192.168.10.1` |
| PC Laboratorio | `GigabitEthernet0/1` | `192.168.20.10` | `192.168.20.1` |
| Server Interno | `GigabitEthernet0/2` | `192.168.30.10` | `192.168.30.1` |

Nella **CLI** del router, rispondere `no` se compare la richiesta di configurazione iniziale. Dal prompt `Router>`, impostare le tre interfacce:

```text
enable
configure terminal
hostname R-OPENDAY
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 192.168.30.1 255.255.255.0
 no shutdown
end
```

Sul server attivare **Services → HTTP** e usare il contenuto della [pagina HTML del laboratorio](intranet-openday.html) come `index.html`. Salvare la topologia con **File → Save As** prima di applicare il filtro.
