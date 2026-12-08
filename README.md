# Biliardo all'Italiana - 5 Birilli (Simulatore Fisico)

![Licenza](https://img.shields.io/badge/Licenza-GPLv3-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-Canvas_2D-E34F26.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg)
![Web Audio API](https://img.shields.io/badge/Audio-Web_Audio_API-009688.svg)
![Fisica](https://img.shields.io/badge/Motore_Fisico-3D_Rotazionale_480Hz-0284C7.svg)

Simulatore interattivo di **Biliardo all'Italiana (specialità 5 Birilli)** realizzato in un singolo file HTML5/JavaScript autocontenuto. Il progetto implementa un motore fisico rotazionale ad alta frequenza calibrato sulle dimensioni e sui materiali di un tavolo internazionale regolamentare da gara.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Biliardo-all-italiana/)

---

## Caratteristiche Principali

### Motore Fisico 3D-Rotazionale
- **Dimensioni e Masse Regolamentari:** Tavolo internazionale da $284 \times 142\text{ cm}$, bilie standard da $61.5\text{ mm}$ di diametro ($210\text{ g}$) e castello centrale composto da 4 birilli bianchi e 1 birillo rosso centrale.
- **Sub-stepping ad Alta Frequenza:** Integrazione numerica a 8 sub-step per frame (circa $480\text{ Hz}$ effettivi a $60\text{ fps}$) per garantire la stabilità e il determinismo delle collisioni multiple.
- **Transizione Strisciamento-Rotolamento:** Calcolo continuo della velocità relativa nel punto di contatto bilia-panno con passaggio dinamico dal regime di strisciamento ($\mu_{\text{slide}} = 0.20$) al regime di rotolamento puro ($\mu_{\text{roll}} = 0.013$).
- **Effetto e Rotazione (Spin):** Gestione completa delle tre componenti di velocità angolare ($\omega_x, \omega_y, \omega_z$):
  - Colpo sopra il centro (*in testa* / top-spin) e sotto il centro (*retro* / back-spin).
  - Effetto laterale ($\omega_z$) con conversione tangenziale sulle sponde in gomma vulcanizzata (*effetto a favorire* ed *effetto inverso*) e trasferimento parziale negli urti bilia-bilia (*throw*).

### Repertorio Colpi Spettacolari
Il simulatore include una raccolta di schemi classici del biliardo all'italiana, auto-calibrati all'avvio sul motore fisico reale:
1. **Ottavina Reale (8 Sponde)**
2. **Giro di 5 Sponde (Striscio)**
3. **Bricolla di Rientro a 2 Sponde**
4. **Garuffa / Rimpallo sul Castello**
5. **Stordito / Colpo in Testa**

### Modalità di Gioco e Arbitraggio
- **Allenamento e Colpi:** Posizionamento libero delle bilie tramite trascinamento sul tavolo, studio delle traiettorie, telemetria in tempo reale (velocità lineare, spin $\omega_z$, spin $\omega_{xy}$, regime di moto sul panno) e scie con dissolvenza automatica al termine del tiro.
- **1 vs CPU:** Partita completa contro un'intelligenza artificiale che calcola la bilia fantasma per indirizzare l'avversaria sul castello centrale.
- **2 Giocatori:** Sfida locale a turni sullo stesso dispositivo.
- **Regolamento 5 Birilli Integrato:** Rilevamento automatico di punti validi e sanzione dei falli.

### Sintesi Sonora Procedurale
Generazione audio in tempo reale tramite **Web Audio API** senza dipendenze esterne, attivabile e disattivabile dalla barra superiore:
- Impatto cuoietto-bilia modulato dall'intensità del colpo e dall'eccentricità del punto d'impatto.
- Risonanza ad alta frequenza delle bilie in resina fenolica negli urti bilia-bilia.
- Smorzamento a bassa frequenza dell'impatto contro le sponde in gomma.
- Sequenza fisica in tre fasi per l'abbattimento dei birilli (contatto iniziale, caduta sull'ardesia e micro-rimbalzo).

---

## Istruzioni di Gioco e Controlli

### 1. Mira e Posizionamento Bilie
- **Direzione di mira:** Cliccare e trascinare direttamente sul panno del tavolo, utilizzare lo slider *Angolo Mira* (con regolazione fine a passi di $\pm 0.2^\circ$) oppure i tasti `Freccia Sinistra` / `Freccia Destra`.
- **Spostamento libero delle bilie (modalità Allenamento & Colpi):** Cliccare e trascinare qualsiasi bilia (Bianca, Gialla o Pallino Rosso) sul tavolo per posizionarla liberamente; i vincoli fisici impediscono automaticamente sovrapposizioni con sponde, altre bilie e birilli.

### 2. Regolazione della Potenza e Tiro
- **Caricamento potenza oscillante:** Tenere premuto il pulsante *ESEGUI TIRO* (con mouse o touch) oppure la `Barra Spaziatrice` (o il tasto `Invio` con pulsante selezionato). La stecca arretra caricando la potenza dal 5% al 100%, sosta per 0,5 secondi al massimo, quindi ritorna verso il minimo sostando altri 0,5 secondi prima di invertire nuovamente la corsa. Rilasciando il pulsante o il tasto si esegue immediatamente il tiro con la potenza raggiunta.
- **Regolazione manuale:** È sempre possibile impostare un valore fisso tramite il cursore *Forza Impulso* (dal 5% al 100%).

### 3. Effetto e Rotazione (Spin)
- Trascinare il mirino sul selettore circolare della bilia nel riquadro *Parametri di Tiro* per spostare il punto d'impatto del cuoietto (pulsante *Centra Palla* per azzerare):
  - **Destra / Sinistra:** Imprime rotazione laterale ($\omega_z$), modificando l'angolo di uscita sulle sponde.
  - **Alto / Basso:** Colpo in testa (accelera il rotolamento) o sotto il centro (retro-spin e stordito).

### 4. Regolamento Punteggi e Falli (5 Birilli)
- **Obiettivo del tiro:** Colpire per prima la bilia dell'avversario (Gialla per G1, Bianca per G2/CPU) indirizzandola verso il castello centrale dei birilli o verso il pallino rosso.
- **Punti validi:**
  - **2 punti** per ogni birillo bianco abbattuto.
  - **4 punti** per il birillo rosso centrale abbattuto.
  - **3 punti** se il pallino rosso viene colpito dalla bilia avversaria.
  - **4 punti** se il pallino rosso viene colpito di rimpallo dalla bilia battente dopo aver già toccato l'avversaria.
- **Falli (punti assegnati all'avversario):**
  - Mancato contatto con la bilia avversaria.
  - Contatto con il pallino rosso prima di aver colpito la bilia avversaria.
  - Abbattimento diretto dei birilli con la propria bilia battente.

### Tabella Riassuntiva Comandi

| Azione | Comando |
| :--- | :--- |
| **Direzione di mira** | Clic e trascinamento sul panno, slider *Angolo Mira* o `Freccia Sinistra` / `Freccia Destra` |
| **Spostamento bilie (Allenamento)** | Clic e trascinamento diretto sopra la bilia desiderata |
| **Punto d'impatto (Effetto)** | Clic e trascinamento sul selettore circolare della bilia battente |
| **Caricamento potenza ed esecuzione** | Tenere premuto *ESEGUI TIRO* o `Barra Spaziatrice` e rilasciare per tirare |
| **Potenza fissa** | Cursore *Forza Impulso* nel pannello laterale (dal 5% al 100%) |
| **Guida rapida in-app** | Pulsante *Istruzioni* nella barra superiore |
| **Audio e Reset** | Pulsanti *Audio ON/OFF*, *Castello* (rialza birilli) e *Reset* |

---

## Installazione ed Esecuzione

Il progetto non richiede compilazione, server backend o installazione di dipendenze locali:

1. Scaricare il file `biliardo_italiana.html` dal repository.
2. Aprirlo direttamente con qualsiasi browser moderno (Chrome, Firefox, Edge, Safari) oppure avviarlo dalla demo online.

*(Nota: la connessione Internet è utilizzata esclusivamente per il caricamento del foglio di stile Tailwind CSS e dei font tipografici via CDN).*

---

## Licenza

Questo progetto è distribuito sotto i termini della licenza **GNU General Public License v3.0 (GPL-3.0)**. Consultare il file `LICENSE` o il testo ufficiale su [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html) per maggiori dettagli.