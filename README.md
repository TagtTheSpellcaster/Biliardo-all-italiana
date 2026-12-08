# Biliardo all'Italiana - 5 Birilli (Simulatore Fisico)

![Licenza](https://img.shields.io/badge/Licenza-GPLv3-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-Canvas_2D-E34F26.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg)
![Web Audio API](https://img.shields.io/badge/Audio-Web_Audio_API-009688.svg)
![Fisica](https://img.shields.io/badge/Motore_Fisico-3D_Rotazionale_480Hz-0284C7.svg)

Simulatore interattivo di **Biliardo all'Italiana (specialità 5 Birilli)** realizzato in un singolo file HTML5/JavaScript autocontenuto. Il progetto implementa un motore fisico rotazionale ad alta frequenza calibrato sulle dimensioni e sui materiali di un tavolo internazionale regolamentare da gara.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Biliardo/](https://tagtthespellcaster.github.io/Biliardo-all-italiana/)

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
- **Allenamento e Colpi:** Studio libero delle traiettorie, telemetria in tempo reale (velocità lineare, spin $\omega_z$, spin $\omega_{xy}$, regime di moto sul panno) e scie con dissolvenza automatica al termine del tiro.
- **1 vs CPU:** Partita completa contro un'intelligenza artificiale che calcola la bilia fantasma per indirizzare l'avversaria sul castello centrale.
- **2 Giocatori:** Sfida locale a turni sullo stesso dispositivo.
- **Regolamento 5 Birilli Integrato:** Rilevamento automatico di punti validi (2 pt per birillo bianco, 4 pt per birillo rosso, 3 pt o 4 pt per il pallino rosso) e sanzione dei falli (mancato contatto con l'avversaria, abbattimento diretto dei birilli con la battente, contatto prematuro con il pallino).

### Sintesi Sonora Procedurale
Generazione audio in tempo reale tramite **Web Audio API** senza dipendenze esterne, con possibilità di attivazione e disattivazione istantanea:
- Impatto cuoietto-bilia modulato dall'intensità del colpo e dall'eccentricità del punto d'impatto.
- Risonanza ad alta frequenza delle bilie in resina fenolica negli urti bilia-bilia.
- Smorzamento a bassa frequenza dell'impatto contro le sponde in gomma.
- Sequenza fisica in tre fasi per l'abbattimento dei birilli (contatto iniziale, caduta sull'ardesia e micro-rimbalzo).

---

## Controlli

| Azione | Comando |
| :--- | :--- |
| **Direzione di mira** | Clic e trascinamento sul tavolo, slider dedicato oppure tasti `Freccia Sinistra` / `Freccia Destra` |
| **Punto d'impatto (Effetto)** | Clic e trascinamento sul selettore circolare della bilia battente |
| **Regolazione potenza (Slider)** | Cursore *Forza Impulso* nel pannello laterale (dal 5% al 100%) |
| **Caricamento potenza oscillante** | Tenere premuta la `Barra Spaziatrice` (la potenza oscilla tra minimo e massimo con pausa di 0,5 secondi agli estremi) e rilasciare per eseguire il tiro |
| **Esecuzione immediata** | Pulsante *ESEGUI TIRO* |

---

## Installazione ed Esecuzione

Il progetto non richiede compilazione, server backend o installazione di dipendenze locali:

1. Scaricare il file `biliardo_italiana.html` dal repository.
2. Aprirlo direttamente con qualsiasi browser moderno (Chrome, Firefox, Edge, Safari).

*(Nota: la connessione Internet è utilizzata esclusivamente per il caricamento del foglio di stile Tailwind CSS e dei font tipografici via CDN).*

---

## Licenza

Questo progetto è distribuito sotto i termini della licenza **GNU General Public License v3.0 (GPL-3.0)**. Consultare il file `LICENSE` o il testo ufficiale su [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html) per maggiori dettagli.
