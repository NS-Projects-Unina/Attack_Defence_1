# Simulazione di Attacco Avanzato e Rilevamento in un'Infrastruttura Aziendale con IoT

Questo progetto è stato sviluppato per il corso di **Network Security** (A.A. 2025/2026) presso l'**Università degli Studi di Napoli Federico II**.

L'obiettivo dell'elaborato è simulare un ambiente aziendale realistico, ispirato alle criticità tipiche delle PMI, per dimostrare come vulnerabilità all'apparenza trascurabili possano condurre a una compromissione sistemica. Il progetto analizza l'intera catena d'attacco (Cyber Kill Chain) e implementa una postura difensiva basata sul monitoraggio proattivo tramite sistemi open-source.

## Architettura del Sistema
L'infrastruttura si articola nei seguenti nodi logici:

* **Attaccante:** Workstation basata su Kali Linux posizionata nella rete esterna.
* **Firewall Edge:** Server Ubuntu che gestisce il filtraggio dei pacchetti tramite `iptables`.
* **Server Vittima:** Ubuntu Server ospitante un container Docker con un'istanza vulnerabile di Apache Tomcat.
* **Sonda Difensiva:** Sistema dedicato all'esecuzione combinata di SNORT (NIDS) e di un honeypot (Pentbox).
* **Dispositivo IoT:** Scheda Arduino Portenta H7 per il monitoraggio fisico (sensori di movimento e acustici) della sala server.
* **SIEM:** Server Wazuh per la centralizzazione, correlazione e analisi dei log.

## Red Team 
La simulazione d'attacco si sviluppa attraverso le seguenti fasi:

1. **Ricognizione Esterna:** Scansione della rete e identificazione del servizio Tomcat esposto sulla porta 8080.
2. **Exploitation:** Esecuzione di codice in remoto (RCE) tramite il deployment di una web shell JSP maligna (pacchettizzata come `.war`).
3. **Privilege Escalation & Docker Escape:** Sfruttamento dei privilegi di root del container per montare la partizione host (`/dev/sda2`) ed evadere tramite `chroot`.
4. **Movimento Laterale:** Mappatura della rete flat interna ed esecuzione di un attacco ARP Spoofing (Man-in-the-Middle) verso il dispositivo IoT.
5. **Persistenza:** Creazione di una backdoor silente tramite l'iniezione di chiavi crittografiche SSH (ED25519).

## Blue Team
La strategia di resilienza (Defense in Depth) si basa sulla convergenza di diverse tecnologie:

* **SNORT (NIDS):** Rilevamento di pattern di rete anomali, port scanning e attacchi di livello 2 come l'ARP poisoning.
* **Pentbox (Honeypot/Deception):** Trappola digitale configurata per simulare servizi vulnerabili, in grado di deviare l'attaccante e registrarne le interazioni.
* **Wazuh (SIEM & HIDS):** Agente centrale per la raccolta dei log, monitoraggio dell'integrità dei file di sistema (FIM) e generazione di allarmi critici basati sul framework MITRE ATT&CK.
* **IoT Security:** Il microcontrollore Arduino analizza il traffico in ingresso (anti-DoS) e inoltra log Syslog al SIEM per ogni intrusione fisica rilevata.

## Tecnologie Utilizzate
* **Sistemi Operativi:** Ubuntu Server, Kali Linux.
* **Containerizzazione:** Docker.
* **Security & Monitoring:** Snort, Wazuh, Pentbox, Nmap, John the Ripper, Iptables.
* **Hardware & IoT:** Arduino Portenta H7, componentistica per sensori.
* **Linguaggi & Protocolli:** JSP, Bash, SSH, ARP, Syslog.

## Autori
* **Filomena Vigliotti** (M63001734)
* **Giuseppe Ruggiero** (M63001719)
