<div align="center">

# 🍏 iOS Screen Mirroring Lab: Vedere iPhone dal PC

**iOS • Linux • Windows • macOS • Wi-Fi (AirPlay) & Cavo USB**

Guida pratica per trasmettere lo schermo e l'audio di iPhone e iPad su Linux, Windows e macOS senza app a pagamento.

</div>

---

## 🏗️ Schema dell'Architettura (AirPlay Wi-Fi vs USB)

```mermaid
flowchart LR
    subgraph IPHONE["📱 Dispositivo iOS (iPhone / iPad)"]
        CC["🎛️ Centro di Controllo<br/>Duplica Schermo (AirPlay)"]
        USB_I["🔌 Porta Lightning / USB-C<br/>(usbmuxd)"]
    end

    subgraph CONN["🔗 Canale di Trasmissione"]
        WIFI["📶 Rete Wi-Fi / Hotspot<br/>(Protocollo AirPlay + mDNS)"]
        CABLE["🔌 Cavo USB Dati<br/>(Latenza Zero)"]
    end

    subgraph PC["💻 Laptop / Desktop"]
        LIN["🐧 Linux: UxPlay + Avahi"]
        WIN["🪟 Windows: UxPlay / Bonjour"]
        MAC["🍎 macOS: AirPlay / iPhone Mirroring"]
    end

    CC -.->|"Flusso Video H.264 & Audio"| WIFI
    USB_I <==>|"Connessione Cablata"| CABLE
    WIFI -.-> LIN
    WIFI -.-> WIN
    WIFI -.-> MAC
    CABLE <==> LIN
    CABLE <==> MAC

    style IPHONE fill:#f5f5f7,stroke:#333333,stroke-width:2px,color:#000
    style CONN fill:#fff8e6,stroke:#f5a623,stroke-width:2px,color:#000
    style PC fill:#eef6fc,stroke:#0078D6,stroke-width:2px,color:#000
```

---

## 🔍 Cosa puoi fare su iOS rispetto ad Android

| Funzionalità | 🐧 Linux / 🪟 Windows (UxPlay) | 🍎 macOS (iPhone Mirroring) |
| :--- | :--- | :--- |
| **Mirroring Video & Audio** | ✅ Sì (fino a 1080p/4K fluido) | ✅ Sì (nativo) |
| **Nessuna App su iPhone** | ✅ Usa AirPlay integrato in iOS | ✅ Integrato nel sistema |
| **Connessione Wi-Fi** | ✅ Sì (stessa rete/hotspot) | ✅ Sì (Wi-Fi + Bluetooth) |
| **Connessione Cavo USB** | ✅ Sì (tramite `usbmuxd`) | ✅ Sì (QuickTime / Finder) |
| **Controllo con Mouse/Tastiera** | ❌ Solo visualizzazione (limite iOS) | ✅ Sì (controllo completo) |

---

## 💻 Step 1: Installazione sui Sistemi Operativi

### 🐧 Linux (Ubuntu / Debian)
Installa **UxPlay** (ricevitore AirPlay open-source) e i servizi per il rilevamento automatico sulla rete e via cavo USB:

```bash
sudo apt update
sudo apt install uxplay avahi-daemon usbmuxd libimobiledevice-utils
```

*(Nota: su Ubuntu 20.04, se `uxplay` non è presente nei repository predefiniti, è possibile installarlo via Snap con `sudo snap install uxplay` oppure compilarlo dal repository ufficiale GitHub `FDH2/UxPlay`).*

### 🪟 Windows (10 / 11)
1. Installa **Bonjour Print Services** (necessario per far rilevare il PC ad AirPlay) oppure **iTunes** dal Microsoft Store.
2. Scarica la release precompilata di **UxPlay** per Windows dalla pagina GitHub ufficiale (`FDH2/UxPlay`) ed estrai la cartella.
3. Avvia `uxplay.exe` dal Prompt dei Comandi o PowerShell.

### 🍎 macOS
* **Con controllo completo (macOS Sequoia + iOS 18):** Apri direttamente l'app nativa **Duplicazione iPhone** (*iPhone Mirroring*).
* **Solo schermo via Wi-Fi:** Attiva **Ricevitore AirPlay** in *Impostazioni di Sistema > Generali > AirDrop e Handoff*.
* **Via cavo USB:** Collega l'iPhone, apri **QuickTime Player**, clicca su *File > Nuova registrazione filmato* e seleziona l'iPhone accanto al pulsante rosso.

---

## 📶 Step 2: Avvio in Wi-Fi (Stessa Rete o Hotspot)

Assicurati che sia l'iPhone sia il computer siano collegati allo **stesso Wi-Fi o Hotspot**:

1. Sul computer (Linux/Windows), avvia il ricevitore nel terminale:
   ```bash
   uxplay -n "PC-Mirror"
   ```
2. Sull'iPhone, apri il **Centro di Controllo** (scorri verso il basso dall'angolo in alto a destra).
3. Tocca l'icona **Duplica schermo** (i due rettangoli sovrapposti).
4. Seleziona **PC-Mirror** dall'elenco: lo schermo e l'audio dell'iPhone appariranno subito sul computer.

---

## 🔌 Step 3: Avvio tramite Cavo USB (Latenza Zero su Linux)

Se la rete Wi-Fi è lenta o l'hotspot blocca il traffico locale:

1. Collega l'iPhone al PC con un cavo **Lightning / USB-C** e tocca **Autorizza** sullo schermo dell'iPhone inserendo il codice di sblocco.
2. Verifica che il servizio USB sia attivo e avvia `uxplay` in modalità cablata:
   ```bash
   sudo systemctl start usbmuxd
   uxplay -vs waylandsink
   ```
   *(Su Ubuntu con sessione X11 standard, usa semplicemente `uxplay` oppure `uxplay -vs ximagesink`).*

---

## 🛠️ Soluzione Problemi Comuni

* **Il PC non compare in "Duplica Schermo" sull'iPhone:**
  * Verifica che il servizio di scoperta rete sia attivo su Linux: `sudo systemctl restart avahi-daemon`.
  * Controlla che l'hotspot o il router non abbiano attiva l'opzione **Client Isolation / AP Isolation** (che blocca la comunicazione tra dispositivi sulla stessa rete).
  * Se usi un firewall su Ubuntu (`ufw`), consenti il traffico mDNS e AirPlay (porta UDP `5353` e porte TCP/UDP `7000-7010`).
* **Schermo nero o scatti video su PC datati:**
  * Forza la decodifica software o riduci la risoluzione massima a 720p:
    ```bash
    uxplay -s 1280x720@30 -avdec
    ```
* **Disconnessione al blocco schermo dell'iPhone:**
  * È un comportamento normale di iOS: quando blocchi lo schermo dell'iPhone, AirPlay sospende la trasmissione video per privacy fino al successivo sblocco.

---

## ⚡ Bonus: Scorciatoia Rapida su Linux (Alias)

Aggiungi un comando rapido al tuo file `~/.bashrc` per avviare subito il ricevitore AirPlay in finestra ridimensionabile:

```bash
echo "alias iphone='uxplay -n \"Ubuntu-AirPlay\" -avdec'" >> ~/.bashrc
source ~/.bashrc
```

D'ora in poi ti basterà aprire il terminale, digitare **`iphone`** e selezionare **Ubuntu-AirPlay** dal Centro di Controllo del tuo iPhone.
