# Simulazione di attacco avanzato e rilevamento in un'infrastruttura aziendale con IoT

Questo progetto è stato sviluppato per il corso di **Network Security** (A.A. 2025/2026) presso l'**Università degli Studi di Napoli Federico II**.

L'obiettivo dell'elaborato è simulare un ambiente aziendale realistico, ispirato alle criticità tipiche delle PMI, per dimostrare come vulnerabilità all'apparenza trascurabili possano condurre a una compromissione sistemica. Il progetto analizza l'intera catena d'attacco (Cyber Kill Chain) e implementa una postura difensiva basata sul monitoraggio proattivo tramite sistemi open-source.

## Architettura del sistema
L'infrastruttura si articola nei seguenti nodi logici:

* **Attaccante:** workstation basata su Kali Linux posizionata nella rete esterna.
* **Firewall Edge:** server Ubuntu che gestisce il filtraggio dei pacchetti tramite `iptables`.
* **Server vittima:** Ubuntu Server ospitante un container Docker con un'istanza vulnerabile di Apache Tomcat.
* **Sonda difensiva:** sistema dedicato all'esecuzione combinata di SNORT (NIDS) e di un honeypot (Pentbox).
* **Dispositivo IoT:** scheda Arduino Portenta H7 per il monitoraggio fisico (sensori di movimento e acustici) della sala server.
* **SIEM:** server Wazuh per la centralizzazione, correlazione e analisi dei log.

## Red Team 
La simulazione d'attacco si sviluppa attraverso le seguenti fasi:

1. **Ricognizione esterna:** scansione della rete e identificazione del servizio Tomcat esposto sulla porta 8080.
2. **Exploitation:** esecuzione di codice in remoto (RCE) tramite il deployment di una web shell JSP maligna (pacchettizzata come `.war`).
3. **Privilege escalation & Docker escape:** sfruttamento dei privilegi di root del container per montare la partizione host (`/dev/sda2`) ed evadere tramite `chroot`.
4. **Movimento laterale:** mappatura della rete flat interna ed esecuzione di un attacco ARP Spoofing (Man-in-the-Middle) verso il dispositivo IoT.
5. **Persistenza:** creazione di una backdoor silente tramite l'iniezione di chiavi crittografiche SSH (ED25519).

## Blue Team
La strategia di resilienza si basa sulla convergenza di diverse tecnologie:

* **SNORT:** rilevamento di pattern di rete anomali, port scanning e attacchi di livello 2 come l'ARP poisoning.
* **Pentbox:** trappola digitale configurata per simulare servizi vulnerabili, in grado di deviare l'attaccante e registrarne le interazioni.
* **Wazuh:** agente centrale per la raccolta dei log, monitoraggio dell'integrità dei file di sistema (FIM) e generazione di allarmi critici basati sul framework MITRE ATT&CK.
* **IoT security:** il microcontrollore Arduino analizza il traffico in ingresso (anti-DoS) e inoltra log Syslog al SIEM per ogni intrusione fisica rilevata.

## Tecnologie utilizzate
* **Sistemi operativi:** Ubuntu Server, Kali Linux.
* **Containerizzazione:** Docker.
* **Security & monitoring:** Snort, Wazuh, Pentbox, Nmap, John the Ripper, Iptables.
* **Hardware & IoT:** Arduino Portenta H7, componentistica per sensori.
* **Linguaggi & protocolli:** JSP, Bash, SSH, ARP, Syslog.

## Autori
* **Filomena Vigliotti** (M63001734)
* **Giuseppe Ruggiero** (M63001719)
