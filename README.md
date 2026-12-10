# Laboratorio di cybersecurity con Cisco Packet Tracer

Una scuola offre una rete agli ospiti e usa un sito interno per il laboratorio. Nella configurazione iniziale, anche gli ospiti riescono ad aprire la pagina riservata. I due scenari permettono di seguire il traffico e configurare un filtro sul router.

![Un ospite raggiunge una pagina riservata della scuola](scenario-introduttivo.png)

## Scenari

| Caso | Che cosa contiene | Che cosa si verifica | Materiale |
| --- | --- | --- | --- |
| **01 · Rete semplificata** | Due PC cablati, un router e un server web. | Il router inoltra la richiesta verso il server interno. Una lista di controllo degli accessi blocca le richieste degli ospiti. | [Guida del Caso 01](01-Caso-semplificato.md) · [Scarica il file .pkt](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/01-Caso.pkt) |
| **02 · Wi-Fi ospiti e rete cablata** | Portatile Wi-Fi, access point, switch, router, portale pubblico e server interno. | Il portatile si collega al Wi-Fi, riceve indirizzo e DNS via DHCP e apre i siti per nome. Il filtro protegge la pagina riservata e lascia accessibile il portale. | [Guida del Caso 02](02-Wi-Fi-ospiti.md) · [Scarica il file .pkt](https://raw.githubusercontent.com/paisleypark3121/openday-cybersecurity/main/02-Wi-Fi-ospiti.pkt) |

## Come usare il laboratorio

Si parte dal **Caso 01** per osservare il ruolo del router e applicare il filtro. Il **Caso 02** riprende la stessa regola e aggiunge i passaggi che precedono la richiesta web: connessione al Wi-Fi, assegnazione dell’indirizzo IP e risoluzione del nome.

I progetti contengono le topologie iniziali. Le guide descrivono i collegamenti, la configurazione, i comandi e i risultati attesi. Per conservare il punto di partenza, salvare le modifiche in una nuova copia. Per ottenere il progetto binario, usare i link **Scarica il file .pkt** oppure il pulsante **Download raw file** nella pagina del file su GitHub.
