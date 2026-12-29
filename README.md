# VaultDoc

![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale_WireGuard-1F2937?style=for-the-badge&logo=tailscale&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy_Reverse_Proxy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![Stirling-PDF](https://img.shields.io/badge/Stirling--PDF-B91C1C?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)

> **Case study personale** dedicato alla progettazione, configurazione e messa in sicurezza di un'infrastruttura web self-hosted per la gestione privata di documenti PDF, accessibile esclusivamente dai miei dispositivi tramite architettura **Zero-Trust**.

---

## Perché ho costruito VaultDoc

La privacy dei dati è un problema sempre più concreto, soprattutto quando si caricano documenti personali su servizi web di terze parti. Partendo dalle competenze che ho acquisito — e che sto continuando ad approfondire — ho voluto progettare e realizzare un servizio self-hosted su una VM Ubuntu locale senza esporre alcuna porta sulla rete pubblica, applicando nella pratica **networking**, **isolamento dei container** e **sicurezza applicativa**.

L'esecuzione di Stirling-PDF isolato all'interno di una macchina virtuale mi permette di elaborare file PDF localmente, mantenendo il controllo completo sui miei documenti e sui miei dati.

---

## Architettura e flusso del traffico

Ogni richiesta attraversa livelli distinti prima di raggiungere l'applicazione backend:

```mermaid

flowchart TD

A["Client personale (macOS / Mobile)"] -->|"HTTPS verso TAILSCALE_IP:443"| B["Tailscale / WireGuard<br/>(Livello 3 - Tunnel cifrato)"]

B -->|"Interfaccia virtuale tailscale0"| C["Host Ubuntu + Docker<br/>(Port Forwarding DNAT)"]

C -->|"Inoltro su caddy-proxy:443"| D["Caddy Reverse Proxy<br/>(Livello 7 - TLS + Edge Auth)"]

D -->|"Credenziali assenti o errate"| E["401 Unauthorized<br/>(Richiesta bloccata)"]

D -->|"Credenziali valide"| F["Rete Docker bridge isolata<br/>(DNS interno + HTTP)"]

F -->|"stirling-pdf:8080"| G["Stirling-PDF<br/>(Login interno disabilitato)"]

```

---

## Stack tecnologico

| Componente | Livello TCP/IP | Ruolo nell'architettura |
| :--- | :--- | :--- |
| **Ubuntu Server (VM)** | Host / OS | Sistema operativo su cui girano Docker e il demone `tailscaled` |
| **Tailscale (WireGuard)** | Livello 3 (Rete / IP) | Mesh VPN privata che collega solo i dispositivi autorizzati |
| **Docker Compose** | Orchestrazione / Rete | Gestione dei servizi e creazione della rete `bridge` isolata |
| **Caddy (`caddy-proxy`)** | Livello 7 (Applicativo) | Reverse proxy, terminazione TLS e punto unico di autenticazione |
| **Stirling-PDF** | Livello 7 (Applicativo) | Applicazione Java/Spring Boot per l'elaborazione locale di PDF |

---

## Scelte tecniche e di sicurezza

> [!IMPORTANT]
> **Defense in Depth (Difesa in profondità):** Tailscale autentica il **dispositivo** a Livello 3 tramite tunnel cifrato WireGuard, mentre Caddy autentica l'**utente** a Livello 7. Anche in caso di accesso indesiderato a un dispositivo della rete privata, l'applicazione resta protetta.

- **Nessuna esposizione su Internet:** le porte `80` e `443` di Caddy sono vincolate esclusivamente all'indirizzo IP dell'interfaccia `tailscale0`. Il container `stirling-pdf` non pubblica alcuna porta sull'host ed è raggiungibile solo dall'interno della rete `bridge` di Docker.
- **Autenticazione sull'Edge (Caddy invece di Stirling-PDF):** il login interno di Stirling-PDF è disabilitato (`enableLogin: false` in `settings.yml`) e centralizzato su Caddy tramite `basic_auth` con hash **bcrypt**. Le richieste non autenticate ricevono immediatamente `401 Unauthorized` e non raggiungono mai il codice Java dell'applicazione, riducendo l'esposizione a eventuali vulnerabilità *pre-auth*.
- **Least Privilege sui volumi:** `Caddyfile` e `auth.caddy` sono collegati tramite *bind mount* in sola lettura (`:ro`), impedendo al container di modificare le proprie configurazioni.
- **Separazione tra codice e segreti:** `.env`, `auth.caddy` e la cartella persistente `data/` sono esclusi dal versionamento tramite `.gitignore` e sostituiti nel repository pubblico dai relativi file `.example`.

---

## Struttura del repository

| File / Cartella | Stato su Git | Descrizione |
| :--- | :--- | :--- |
| `docker-compose.yml` | Tracciato | Definizione dei servizi, rete `bridge` e volumi `:ro` |
| `Caddyfile` | Tracciato | Regole globali, terminazione TLS (`default_sni` + `tls internal`) e `reverse_proxy` |
| `.env.example` | Tracciato | Template pubblico per la variabile `TAILSCALE_IP` |
| `auth.caddy.example` | Tracciato | Template pubblico per la configurazione `basic_auth` |
| `.gitignore` | Tracciato | Regole di esclusione per file sensibili e volumi locali |
| `.env`, `auth.caddy`, `data/` | **Ignorati** | Segreti, hash bcrypt e dati persistenti locali |

---

## Problemi reali affrontati e risolti

| Problema riscontrato | Causa individuata | Soluzione applicata |
| :--- | :--- | :--- |
| **Errore TLS verso indirizzo IP** | Assenza del campo `SNI` (*Server Name Indication*) durante il `ClientHello` verso un IP | Configurato `default_sni` nel `Caddyfile` insieme a `tls internal` |
| **Avviso certificato non fidato in `curl`** | Certificato firmato dalla CA locale di Caddy, non presente nello store di sistema | Verifica con `curl -vk` per distinguere l'avviso atteso da reali errori di handshake |
| **Stato `unhealthy` all'avvio della VM** | Picco di CPU al ~100% durante l'inizializzazione della JVM / Spring Boot | Analisi di `docker logs` per confermare l'avvio regolare dopo la fase iniziale |
| **Esposizione accidentale di `auth.caddy`** | File tracciato da Git prima di essere aggiunto a `.gitignore` | Rimozione con `git rm --cached`, aggiornamento `.gitignore` e rotazione della password/hash |

> [!NOTE]
> Per verificare la connettività interna senza esporre porte, ho utilizzato `docker exec` e i log applicativi (`docker logs`), distinguendo chiaramente il **Port Forwarding (DNAT)** gestito dal kernel Linux (Livello 3/4) dal **Reverse Proxying** gestito da Caddy (Livello 7).

---

## Competenze consolidate

- Differenza pratica tra **Port Forwarding (DNAT)** e **Reverse Proxying**.
- Funzionamento di **IP**, **porte** e **socket**, oltre alla risoluzione DNS interna di Docker.
- Incapsulamento di pacchetti IP in tunnel **WireGuard/UDP** tramite interfaccia virtuale `TUN`.
- Gestione sicura dei repository Git (`.gitignore`, rotazione segreti, file `.example`).
- Debug sistematico di rete e container tramite `curl -vk`, `docker compose ps` e `docker logs`.
