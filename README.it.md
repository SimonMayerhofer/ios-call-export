# 📱 iOS Call Exporter

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14%2B-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-orange.svg" alt="Platforms">
  <img src="https://img.shields.io/badge/Data-Privacy%20First-success.svg" alt="Privacy First">
</p>

[🇮🇹 Leggi in Italiano](README.it.md) | [🇬🇧 English](README.md)

**Esporta l'intera cronologia delle chiamate del tuo iPhone direttamente dai tuoi backup locali in un bellissimo file Excel/CSV.**

Che tu abbia bisogno di archiviare le chiamate per scopi di fatturazione, requisiti legali o analisi personali, **iOS Call Exporter** è lo strumento più completo e attento alla privacy disponibile. Funziona completamente offline, decrittografando i tuoi backup di iTunes/macOS in tempo reale.

### 🌟 Perché Scegliere iOS Call Exporter?
* 🔒 **Privacy al 100%**: Tutto viene eseguito localmente sul tuo computer. La password del tuo backup e i dati delle tue chiamate non lasciano mai la tua macchina.
* 🔍 **Rilevamento Automatico dei Backup**: Non serve cercare manualmente le cartelle. L'app scansiona automaticamente i percorsi di default di **iTunes/Finder** e **iMazing** su macOS e Windows, e presenta tutti i backup rilevati ordinati per data.
* 📂 **File Explorer (Backup & Live)**: Un file manager integrato che ti permette di esplorare l'interno dei tuoi backup crittografati OPPURE direttamente la memoria di un dispositivo iOS collegato via Wi-Fi/USB per estrarre qualsiasi file al volo.
* 📞 **Supporto VoIP**: Non esporta solo le chiamate standard. Rileva e formatta automaticamente le chiamate di **WhatsApp, Microsoft Teams, FaceTime, Telegram** e molte altre app.
* 📇 **Riconoscimento Contatti Intelligente**: Dì addio ai numeri di telefono illeggibili. Il tool analizza la tua rubrica iOS per associare il nome corretto a ogni chiamata.
* 📊 **Ottimizzato per Excel**: Genera un file CSV studiato appositamente per evitare la fastidiosa notazione scientifica di Microsoft Excel, includendo durate leggibili e prefissi internazionali.
* 📅 **Sincronizzazione Google Calendar**: Include uno script opzionale per inviare la cronologia chiamate direttamente sul tuo calendario Google.

---

### 📸 Demo e Interfaccia

#### Applicazione Desktop Moderna (GUI)
Un'interfaccia elegante (con tema scuro integrato) che rileva automaticamente i tuoi backup. Inserisci la password ed esporta!
<p align="center">
  <img src="assets/gui_mockup.png" width="600" alt="Mockup dell'interfaccia di iOS Call Exporter">
</p>

#### Dashboard Web Interattive
Pagine web offline interattive per esplorare, filtrare ed esportare chiamate e messaggi con temi Chiaro e Scuro integrati.
<p align="center">
  <img src="assets/calls_dark.png" width="650" alt="Dashboard Web Chiamate (Modalità Scura)">
</p>
<p align="center">
  <img src="assets/messages_light.png" width="650" alt="Dashboard Web Messaggi (Modalità Chiara)">
</p>

#### File Excel Pulito e Ordinato
Dati elaborati e pronti per tabelle pivot o report aziendali.
<p align="center">
  <img src="assets/data_mockup.png" width="650" alt="Mockup dei dati esportati">
</p>

#### 📄 CSV Esportato — Cosa Otterrai
Ecco un'anteprima reale del file esportato aperto in Excel. Ogni riga rappresenta una chiamata, con tutti i metadati analizzati e arricchiti automaticamente:
<p align="center">
  <img src="assets/csv_export_example.png" width="700" alt="Esempio di CSV esportato aperto in Excel">
</p>

<details>
<summary><strong>🔍 Esempio CSV grezzo (clicca per espandere)</strong></summary>

```csv
id;unique_id;start;end;contact_name;phone_number;duration;duration_seconds;direction;call_type;answered;country_code;service_provider;location
111;78FFE58A-...;2025-10-18 20:38:16;2025-10-18 20:38:45;Maria Rossi;="+393471234567";00:00:29;29;Incoming;Phone;True;IT;com.apple.Telephony;Italia
98;21F655FA-...;2025-10-20 10:05:22;2025-10-20 10:05:27;;="+393495678901";00:00:05;5;Incoming;Phone;True;IT;com.apple.Telephony;Italia
45;02EC87D5-...;2025-10-23 17:10:25;2025-10-23 17:10:25;;="+393397654321";00:00:00;0;Missed;Phone;False;IT;com.apple.Telephony;Italia
120;F9060753-...;2025-10-31 21:45:28;2025-10-31 21:45:51;Francesco Verdi;="+393423456789";00:00:23;23;Outgoing;FaceTime Video;True;;com.apple.FaceTime;Italia
3008;7E34EFB5-...;2026-05-27 15:56:35;2026-05-27 16:10:45;Anna Colombo;="+393283210456";00:14:09;849;Incoming;WhatsApp;True;;net.whatsapp.WhatsApp;Italia
```

> **Nota:** I numeri di telefono sono avvolti in `="+39..."` per impedire a Excel di convertirli in notazione scientifica.

</details>

---

### 🚀 Guida Rapida (Per Tutti gli Utenti)

Vuoi ottenere la tua cronologia chiamate subito? Segui questi tre semplici passaggi:

#### Step 1: Crea un Backup Crittografato
Apple richiede che i backup siano crittografati con password per includere i registri delle chiamate private.
1. Collega l'iPhone al Mac/PC con un cavo.
2. Apri il **Finder** (su macOS) o **iTunes/Dispositivi Apple** (su Windows) e seleziona l'iPhone.
3. Spunta la casella **"Crittografa backup locale"** e imposta una password (scrivitela!).
4. Clicca su **"Effettua backup adesso"** e attendi la fine.

#### Step 2: Scarica il Programma
Per eseguire questo strumento, hai bisogno di **Python 3.14+** e **uv** (un gestore di pacchetti velocissimo).
1. Scarica o clona questo repository.
2. Apri il terminale (o Prompt dei Comandi) nella cartella scaricata.
3. Esegui questo comando per installare tutto automaticamente:
   ```bash
   uv sync
   ```

#### Step 3: Esporta!
Avvia l'interfaccia grafica digitando:
```bash
uv run python gui.py
```
*L'app troverà automaticamente il tuo backup da iTunes/Finder o iMazing. Inserisci la password, scegli dove salvare il CSV, ed è fatta!*

> 💡 **Suggerimento:** Se usi **iMazing** per gestire i backup del tuo iPhone, iOS Call Exporter rileva anche quelli — nessuna configurazione aggiuntiva richiesta.

---

### 💻 Guida per Sviluppatori (CLI e Automazione)

Se preferisci il terminale o vuoi automatizzare l'esportazione, puoi usare direttamente l'interfaccia a riga di comando (CLI).

#### Utilizzo Base della CLI
```bash
uv run python export_calls.py
```
*Di default, lo script rileva l'ultimo backup da iTunes/Finder o iMazing e genera un file `calls.csv`.*

#### 🔍 Rilevamento Automatico dei Backup
Sia la GUI che la CLI scansionano automaticamente i seguenti percorsi per trovare i backup iOS validi:

| Piattaforma | Sorgente | Percorso |
|---|---|---|
| **macOS** | iTunes / Finder | `~/Library/Application Support/MobileSync/Backup/` |
| **macOS** | iMazing | `~/Library/Application Support/iMazing/Backups/` |
| **Windows** | iTunes (legacy) | `%APPDATA%\Apple Computer\MobileSync\Backup\` |
| **Windows** | Apple Devices | `%USERPROFILE%\Apple\MobileSync\Backup\` |
| **Windows** | iMazing | `%APPDATA%\iMazing\Backups\` |

I backup vengono validati controllando la presenza di `Manifest.db` e ordinati automaticamente per data di modifica (il più recente per primo).

> Se il tuo backup si trova in una posizione non standard, puoi sempre specificarlo manualmente con `--backup-dir` oppure cliccando "Sfoglia..." nella GUI.

#### Opzioni Avanzate
```text
--backup-dir PATH    Percorso di un backup specifico
--output, -o PATH    Percorso di output (default: calls.csv)
--passphrase TEXT    Password del backup (evita il prompt interattivo)
--excel              Formatta il CSV appositamente per Excel (usa il punto e virgola)
```

#### Automazione Password (`.env` o Keychain)
Per esecuzioni automatiche puoi passare la password silenziosamente:
1. Variabile `BACKUP_PASSPHRASE` in un file `.env`.
2. Variabile `OP_BACKUP_REF` (per 1Password) in `.env`.
3. **Portachiavi di macOS**:
   ```bash
   security add-generic-password -a "$USER" -s "ios-backup-passphrase" -w
   ```

#### Sincronizzazione Webhook (Google Calendar)
Puoi inviare automaticamente le chiamate risposte a un webhook (es. n8n, Zapier) per sincronizzarle su Google Calendar.
```bash
cp .env.example .env
# Modifica .env e inserisci il tuo WEBHOOK_URL
uv run python send_to_webhook.py --weeks 4
```

---

### 🚫 Escludere Contatti dai Report

Puoi escludere contatti specifici o numeri di telefono da tutti i report esportati (CSV e HTML). Ci sono **due metodi** che funzionano insieme:

#### Metodo 1: File di Testo (Consigliato per Modifiche in Blocco)
Crea un file di testo nella cartella `0-Exportes/` con il nome `exclusions_<NomeDispositivo>.txt`.  
Oppure clicca semplicemente **"📄 Apri File Esclusioni"** nella GUI — creerà il file per te e lo aprirà nell'editor predefinito.

```text
# Le righe che iniziano con # sono commenti
# Una voce per riga
# I nomi vengono cercati parzialmente (senza distinguere maiuscole/minuscole)

Mario Rossi
Anna Bianchi

# I numeri di telefono usano il prefisso TEL:
TEL:+393471234567
TEL:800123456
```

> 💡 **Suggerimento:** Il matching è parziale. Scrivere `Rossi` escluderà tutti i contatti che contengono "Rossi" (es. "Maria Rossi", "Luca Rossini"). Lo stesso vale per i numeri — `TEL:347` escluderà qualsiasi numero che contiene `347`.

#### Metodo 2: GUI (Selezione Interattiva)
Nella scheda **"⚙️ Filtri & Esclusioni"**:
1. Clicca **"🔄 Carica dal Backup"** per caricare tutti i contatti dal backup
2. Usa la **barra di ricerca** per trovare velocemente i contatti
3. **Clicca una volta** su qualsiasi riga per attivare/disattivare l'esclusione
4. Clicca **"💾 Salva Esclusioni"** per salvare

> Entrambi i metodi vengono automaticamente **uniti** — le voci del file di testo e le impostazioni della GUI vengono combinate e deduplicate.

Vedi [`0-Exportes/exclusions_example.txt`](0-Exportes/exclusions_example.txt) per un esempio completo con annotazioni.

---

### 📋 Struttura del CSV Esportato

| Colonna | Descrizione |
|---|---|
| `start` / `end` | Orario inizio/fine (`YYYY-MM-DD HH:MM:SS`) |
| `contact_name` | Nome associato estrapolato dalla rubrica |
| `phone_number` | Numero o email originale |
| `country_prefix` | Prefisso internazionale (es. `+39`) |
| `duration` | Formato leggibile (`HH:MM:SS`) |
| `direction` | `Incoming` (Entrata), `Outgoing` (Uscita), o `Missed` (Persa) |
| `call_type` | `Phone`, `FaceTime`, `Whatsapp`, `Teams`, ecc. |

---

### ⚠️ Limitazioni
- iOS conserva solo le ultime ~1.000 chiamate circa (o circa 1 anno di storico). Le chiamate più vecchie vengono eliminate definitivamente dal sistema operativo.
- Se un contatto è stato cancellato dalla rubrica prima dell'esecuzione del backup, il suo nome non può essere recuperato.
- **DEVI obbligatoriamente abilitare il Backup Crittografato.** Per ragioni di privacy, Apple non inserisce i file del registro chiamate nei backup normali (senza password).
