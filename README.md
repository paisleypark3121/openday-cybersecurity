# La rete degli ospiti vede troppo?

**Demo di 4–5 minuti · Due studenti · Cisco Packet Tracer**

**[Scaricate direttamente `01-Caso.pkt`](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/01-Caso.pkt).** Se siete nella pagina del file su GitHub, usate **Download raw file**. Salvando la pagina con **Salva con nome** del browser, scaricate una pagina HTML che Packet Tracer rifiuta. Se il file scaricato direttamente dà ancora errore, usate la [procedura di ricostruzione](#ricostruite-il-caso-01-in-packet-tracer).

Per mostrare anche la connessione vera e propria, usate il [Caso 02 — Wi-Fi ospiti e rete via cavo](02-Wi-Fi-ospiti.md). [Scaricate direttamente il progetto `02-Wi-Fi-ospiti.pkt`](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/02-Wi-Fi-ospiti.pkt).

Durante l’open day, un visitatore segnala che dal PC degli ospiti si apre una pagina riservata al laboratorio. Gli studenti verificano la segnalazione, individuano dove applicare il filtro e inseriscono la regola dal vivo.

**Studente 1** presenta il caso e spiega al pubblico che cosa si vede. **Studente 2** usa Packet Tracer, inserisce i comandi e ripete le prove.

## Mostrate lo scenario

![Un visitatore si collega al Wi-Fi degli ospiti e apre una pagina riservata al personale](scenario-introduttivo.png)

Aprite con questa immagine. «Immaginate di essere qui all’open day. Vi collegate al Wi-Fi degli ospiti e riuscite ad aprire una pagina riservata al personale della scuola. Come possiamo bloccare quell’accesso?»

## Passate allo schema della rete

![Schema del caso con il percorso indesiderato dal PC Ospite al server interno e l’accesso previsto dal PC Laboratorio](scenario-rete-ospiti.png)

Indicate il percorso rosso. «Il PC degli ospiti, passando dal router, riesce ad aprire una pagina riservata al personale. Adesso ricreiamo la stessa situazione in Packet Tracer e vediamo dove possiamo fermare la richiesta.»

## Prima della demo

Aprite il Caso 01 in modalità **Realtime** e mostrate la topologia. In questo primo caso il PC Ospite rappresenta la rete degli ospiti ed è collegato via cavo. Il router collega tre reti. Il PC Ospite entra dalla porta `GigabitEthernet0/0`, il PC Laboratorio da `GigabitEthernet0/1` e il server è collegato a `GigabitEthernet0/2`. Per tutte le prove usate lo stesso indirizzo, `http://192.168.30.10/`.

## 1. Mostrate il problema

1. **Presentate la segnalazione.** «Il PC degli ospiti riesce davvero ad aprire una pagina del laboratorio? Facciamo la prova.»
2. **Mostrate la pagina.** Sul **PC Ospite** aprite **Desktop → Web Browser**, digitate `http://192.168.30.10/` e premete **Go**. Sullo schermo compare **Area riservata del laboratorio**, con la fascetta **Riservato al personale** e il registro delle attrezzature. Indicate la fascetta al pubblico. È la prova che l’ospite può accedere alla pagina.
3. **Seguite la richiesta.** Passate a **Simulation**. In **Edit Filters** lasciate visibili **TCP** e **HTTP**, poi avviate una nuova richiesta dal PC Ospite. Usate **Capture/Forward** per far avanzare gli eventi fino al router. Indicate la porta da cui arriva il traffico degli ospiti. «Possiamo mettere il filtro qui, all’ingresso della rete degli ospiti.» Tornate a **Realtime** prima di aprire la CLI.

## 2. Inserite la regola davanti al pubblico

Sul router **R-OPENDAY** aprite **CLI** e premete Invio per visualizzare il prompt. Se termina con `>`, digitate `enable`. Dal prompt `R-OPENDAY#` inserite questi comandi, una riga alla volta.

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

Mentre lo studente inserisce i comandi, il compagno spiega la scelta. «La prima regola blocca il traffico degli ospiti diretto al server interno. La seconda lascia passare il traffico verso le altre destinazioni. Applichiamo la lista alla porta da cui entrano gli ospiti.»

## 3. Rifate le prove

Chiudete e riaprite la finestra del browser del **PC Ospite**, poi digitate nuovamente l’indirizzo e premete **Go**. Ripetete la prova dal **PC Laboratorio**.

| Nuova richiesta alla stessa pagina | Risultato atteso |
| --- | --- |
| Dal **PC Ospite** | La pagina non si apre. Il browser può impiegare qualche secondo a mostrare l’errore. |
| Dal **PC Laboratorio** | Si apre **Area riservata del laboratorio**. |

«Abbiamo bloccato l’accesso agli ospiti e verificato che il laboratorio può ancora usare il server.»

## Ripartite per il gruppo successivo

Chiudete il progetto scegliendo **No** quando Packet Tracer chiede se salvare le modifiche, poi riaprite `01-Caso.pkt`. Fate una prova generale sul PC dello stand seguendo il percorso completo, dall’accesso iniziale al controllo da entrambi i PC.

[Guida Cisco alle liste di controllo degli accessi](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html) · [Guida Cisco alla modalità Simulation](https://tutorials.ptnetacad.net/help/default/mode_simulation.htm)

## Ricostruite il Caso 01 in Packet Tracer

In **File → New**, inserite un router **2911**, due **PC-PT** e un **Server-PT**. Collegate `FastEthernet0` di ciascun dispositivo al router usando **Automatically Choose Connection Type**. In **Desktop → IP Configuration** impostate i valori della tabella con maschera `255.255.255.0`.

| Dispositivo | Porta del router | Indirizzo | Gateway |
| --- | --- | --- | --- |
| PC Ospite | `GigabitEthernet0/0` | `192.168.10.10` | `192.168.10.1` |
| PC Laboratorio | `GigabitEthernet0/1` | `192.168.20.10` | `192.168.20.1` |
| Server Interno | `GigabitEthernet0/2` | `192.168.30.10` | `192.168.30.1` |

Sul router aprite **CLI**, rispondete `no` se compare la configurazione iniziale e inserite i comandi dal prompt `Router>`.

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

Sul server, in **Services → HTTP**, attivate **HTTP** e sostituite `index.html` con il contenuto della [pagina dimostrativa](intranet-openday.html). Verificate che la pagina si apra da entrambi i PC. Salvate con **File → Save As** come `01-Caso.pkt`, poi chiudete e riaprite il file prima della dimostrazione.
