# Corso di  Radiomica per Studenti di RADIOMICA (U4196)	MEDICINA E CHIRURGIA (P63)	- Corso generico	U4193 - DIAGNOSTICA PER IMMAGINI

**Materiale didattico per l'analisi radiomica**

---

## 📚 Indice

1. [Introduzione](#introduzione)
2. [Cosa Contiene Questo Sito](#contenuti)
3. [Prerequisiti](#prerequisiti)
4. [Lo strumento PyRadiomics: Come si Installa](#installazione)
5. [Come Usare i Notebook](#notebook)
6. [Come Usare gli Script Python](#script)
7. [Struttura del Repository](#struttura)
8. [FAQ](#faq)
9. [Risorse Aggiuntive](#risorse)
10. [Supporto](#supporto)

---

## 🎯 Introduzione

Questo repository contiene materiale didattico completo per studenti di medicina che vogliono imparare la **radiomica** e l'uso di **PyRadiomics**.

### Cos'è la Radiomica?

La **radiomica** è una tecnica che estrae un grande numero di caratteristiche quantitative (features) dalle immagini mediche (TC, RM, PET). Queste features possono essere utilizzate per:

- 🔬 **Caratterizzare tumori** (benigno vs maligno)
- 📊 **Predire la prognosi** e la risposta al trattamento
- 🧬 **Fenotipizzazione non invasiva** (es. mutazioni genetiche)
- 🏥 **Supportare decisioni cliniche** con dati oggettivi

### Cos'è PyRadiomics?

**PyRadiomics** è una libreria Python open-source sviluppata da ricercatori di Harvard e MIT per l'estrazione standardizzata di features radiomiche.

---

## 📦 Cosa Contiene Questo Sito {#contenuti}

### 📓 Notebook Jupyter (per Google Colab o Jupyter)

1. **`01_Introduzione_PyRadiomics.ipynb`**
   - 🎓 Livello: Principiante
   - ⏱️ Durata: 30-45 minuti
   - 📝 Contenuto:
     - Installazione e setup
     - Primo esempio di estrazione features
     - Interpretazione risultati
     - Visualizzazione immagini mediche

2. **`02_Caso_Clinico_Nodulo_Polmonare.ipynb`**
   - 🎓 Livello: Intermedio
   - ⏱️ Durata: 60-90 minuti
   - 📝 Contenuto:
     - Caso clinico reale: nodulo polmonare
     - Analisi dettagliata features (forma, intensità, texture)
     - Interpretazione clinica
     - Confronto con valori di riferimento
     - Best practices e limiti

3. **`03_Analisi_Machine_Learning.ipynb`**
   - 🎓 Livello: Avanzato
   - ⏱️ Durata: 90-120 minuti
   - 📝 Contenuto:
     - Preparazione dataset radiomic
     - Feature selection
     - Training modelli ML (Logistic Regression, Random Forest, SVM)
     - Valutazione performance (ROC, AUC)
     - Interpretazione clinica dei risultati

### 🐍 Script Python Standalone

1. **`esempio_01_base.py`**
   - Script base per estrazione features
   - Eseguibile localmente senza Jupyter
   - Commenti dettagliati in italiano

2. **`esempio_02_avanzato.py`**
   - Configurazione personalizzata
   - Confronto tra diverse configurazioni
   - Feature selection avanzata

---

## ✅ Prerequisiti {#prerequisiti}

### Conoscenze Richieste

- ✅ Nozioni base di Python (variabili, funzioni, cicli)
- ✅ Familiarità con concetti medici base (TC, RM, noduli, lesioni)
- ⚠️ **NON** è richiesta esperienza pregressa in programming avanzato

### Software Necessario

#### Opzione A: Google Colab (CONSIGLIATA per principianti)

**Vantaggi:**
- ✅ Nessuna installazione necessaria
- ✅ Funziona nel browser
- ✅ Risorse cloud gratuite (CPU/GPU)
- ✅ Ideale per studenti

**Requisiti:**
- Account Google (gratuito)
- Browser web moderno
- Connessione internet

#### Opzione B: Installazione Locale

**Vantaggi:**
- ✅ Lavoro offline
- ✅ Maggiore controllo
- ✅ Migliori performance su grandi dataset

**Requisiti:**
- Python 3.7 o superiore
- 4GB+ RAM
- 2GB spazio disco

---

## 🚀 Lo strumento PyRadiomics: Come si Installa {#installazione}

### Opzione A: Google Colab (NESSUNA INSTALLAZIONE)

1. **Apri Google Colab**: https://colab.research.google.com/

2. **Carica un notebook**:
   - Click su "File" → "Apri notebook"
   - Vai alla tab "GitHub"
   - Incolla l'URL di questo repository
   - Seleziona il notebook desiderato (es. `01_Introduzione_PyRadiomics.ipynb`)

3. **Esegui le celle**:
   - La prima cella installerà automaticamente PyRadiomics
   - Premi `Shift + Enter` per eseguire ogni cella
   - Segui le istruzioni nei commenti

**✅ Fatto! Puoi iniziare subito.**

---

### Opzione B: Installazione Locale

#### Passo 1: Installa Python

**Windows:**
1. Scarica Python da: https://www.python.org/downloads/
2. Durante l'installazione, **spunta "Add Python to PATH"**
3. Completa l'installazione

**macOS:**
```bash
# Usa Homebrew (se installato)
brew install python

# Oppure scarica da python.org
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

#### Passo 2: Verifica Installazione Python

Apri il terminale (o Prompt dei comandi su Windows) e digita:

```bash
python --version
# o
python3 --version
```

Dovresti vedere qualcosa come: `Python 3.9.7`

#### Passo 3: Crea Ambiente Virtuale (CONSIGLIATO)

Un ambiente virtuale isola le librerie del progetto.

```bash
# Crea ambiente virtuale
python -m venv venv_pyradiomics

# Attiva l'ambiente virtuale

# Su Windows:
venv_pyradiomics\Scripts\activate

# Su macOS/Linux:
source venv_pyradiomics/bin/activate
```

Dopo l'attivazione, dovresti vedere `(venv_pyradiomics)` prima del prompt.

#### Passo 4: Installa Librerie

```bash
# Librerie essenziali
pip install pyradiomics SimpleITK pandas numpy

# Librerie per visualizzazione
pip install matplotlib seaborn

# Librerie per machine learning
pip install scikit-learn

# Jupyter (per eseguire i notebook localmente)
pip install jupyter
```

**Installazione tutto-in-uno:**
```bash
pip install pyradiomics SimpleITK pandas numpy matplotlib seaborn scikit-learn jupyter
```

#### Passo 5: Verifica Installazione

```bash
python -c "import radiomics; print(radiomics.__version__)"
```

Se vedi un numero di versione (es. `3.0.1`), l'installazione è riuscita! ✅

#### Passo 6: Scarica il Repository

**Opzione 6A: Con Git**
```bash
git clone https://github.com/TUO_USERNAME/MyRadiomic.git
cd MyRadiomic
```

**Opzione 6B: Download ZIP**
1. Clicca su "Code" → "Download ZIP" su GitHub
2. Estrai il file ZIP
3. Apri il terminale nella cartella estratta

---

## 📓 Come Usare i Notebook {#notebook}

### Su Google Colab

1. **Apri il notebook** (vedi sezione Installazione → Opzione A)

2. **Esegui le celle in ordine**:
   - Click sulla prima cella
   - Premi `Shift + Enter` (o click sull'icona ▶️)
   - Attendi il completamento (vedrai un ✅)
   - Passa alla cella successiva

3. **Leggi i commenti**:
   - Ogni cella ha commenti dettagliati in italiano
   - Spiega cosa fa il codice e perché

4. **Salva il tuo lavoro**:
   - "File" → "Salva una copia in Drive"
   - Le modifiche sono salvate nel tuo Google Drive

### Localmente con Jupyter

1. **Attiva l'ambiente virtuale** (se creato):
   ```bash
   source venv_pyradiomics/bin/activate  # macOS/Linux
   # oppure
   venv_pyradiomics\Scripts\activate     # Windows
   ```

2. **Avvia Jupyter**:
   ```bash
   cd MyRadiomic/notebooks
   jupyter notebook
   ```

3. **Apri il notebook nel browser**:
   - Si aprirà automaticamente il browser
   - Click sul notebook desiderato (es. `01_Introduzione_PyRadiomics.ipynb`)

4. **Esegui le celle**: Come su Colab (Shift + Enter)

---

## 🐍 Come Usare gli Script Python {#script}

Gli script Python (`.py`) possono essere eseguiti direttamente dal terminale.

### Esecuzione Base

```bash
# Naviga nella cartella
cd MyRadiomic/esempi_standalone

# Esegui lo script
python esempio_01_base.py
```

### Cosa Fanno gli Script?

#### `esempio_01_base.py`

**Cosa fa:**
1. Scarica automaticamente dati di esempio
2. Carica un'immagine medica (MRI cervello)
3. Estrae features radiomiche
4. Salva i risultati in CSV

**Output:**
- `features_estratte.csv`: Tutte le features in formato tabellare

**Esecuzione:**
```bash
python esempio_01_base.py
```

**Durata:** ~30 secondi

---

#### `esempio_02_avanzato.py`

**Cosa fa:**
1. Mostra configurazioni personalizzate di PyRadiomics
2. Confronta risultati con diversi parametri
3. Estrae solo features specifiche
4. Crea grafici comparativi (se matplotlib installato)

**Output:**
- `features_config_personalizzata.csv`
- `confronto_bin_width.csv`
- `features_specifiche.csv`
- `confronto_configurazioni.png` (grafico)

**Esecuzione:**
```bash
python esempio_02_avanzato.py
```

**Durata:** ~1-2 minuti

---

## 📁 Struttura del Repository {#struttura}

```
MyRadiomic/
│
├── README.md                          # Questo file
│
├── notebooks/                         # Jupyter Notebooks (Google Colab)
│   ├── 01_Introduzione_PyRadiomics.ipynb
│   ├── 02_Caso_Clinico_Nodulo_Polmonare.ipynb
│   └── 03_Analisi_Machine_Learning.ipynb
│
├── esempi_standalone/                 # Script Python eseguibili
│   ├── esempio_01_base.py
│   └── esempio_02_avanzato.py
│
└── dati_esempio/                      # (creata automaticamente)
    ├── brain1_image.nrrd              # Scaricati automaticamente
    └── brain1_label.nrrd
```

---

## ❓ FAQ (Domande Frequenti) {#faq}

### 1. Quali sono i formati di immagini supportati?

PyRadiomics supporta molti formati tramite SimpleITK:
- ✅ **DICOM** (.dcm) - standard in radiologia
- ✅ **NIfTI** (.nii, .nii.gz) - comune in ricerca
- ✅ **NRRD** (.nrrd) - Nearly Raw Raster Data
- ✅ **MetaImage** (.mha, .mhd)
- ✅ Molti altri (TIFF, PNG, JPG per 2D)

### 2. Posso usare le mie immagini mediche?

**Sì!** Segui questi passi:

1. **Assicurati di avere**:
   - L'immagine (es. TC, RM)
   - La maschera di segmentazione (ROI)

2. **Segmentazione**:
   - Puoi creare la maschera con software gratuiti:
     - **3D Slicer**: https://www.slicer.org/ (CONSIGLIATO)
     - **ITK-SNAP**: http://www.itksnap.org/
     - **MITK Workbench**: https://www.mitk.org/

3. **Nel codice**, sostituisci i percorsi:
   ```python
   extractor.execute('TUA_IMMAGINE.nrrd', 'TUA_MASCHERA.nrrd')
   ```

### 3. Quanto tempo richiede l'estrazione?

Dipende da:
- **Dimensione immagine**: Più voxel = più tempo
- **Numero di features**: 100+ features richiedono ~10-60 secondi
- **Computer**: CPU più veloce = estrazione più rapida

**Tempi tipici:**
- Piccola ROI (10x10x10 voxel): ~5-10 secondi
- Media ROI (50x50x20 voxel): ~20-40 secondi
- Grande ROI (100x100x50 voxel): ~60-120 secondi

### 4. Errore: "ModuleNotFoundError: No module named 'radiomics'"

**Soluzione:**
```bash
# Verifica se sei nell'ambiente virtuale
# Dovresti vedere (venv_pyradiomics) nel prompt

# Se non attivo, attivalo:
source venv_pyradiomics/bin/activate  # macOS/Linux
# oppure
venv_pyradiomics\Scripts\activate     # Windows

# Reinstalla
pip install pyradiomics
```

### 5. Errore durante il download dati su Colab

**Soluzione:**
```python
# In una cella di Colab, esegui:
!wget https://github.com/AIM-Harvard/pyradiomics/raw/master/data/brain1_image.nrrd
!wget https://github.com/AIM-Harvard/pyradiomics/raw/master/data/brain1_label.nrrd
```

### 6. Come interpreto le features?

Consulta:
1. **Notebook 01**: Spiega le categorie principali
2. **Notebook 02**: Interpretazione clinica dettagliata
3. **Documentazione ufficiale**: https://pyradiomics.readthedocs.io/en/latest/features.html

### 7. Posso usare PyRadiomics per tesi/ricerca?

**Sì!** PyRadiomics è open-source e ampiamente validato.

**Per uso in ricerca:**
- ✅ Cita la pubblicazione originale:
  > *van Griethuysen et al. (2017). Computational Radiomics System to Decode the Radiographic Phenotype. Cancer Research, 77(21), e104–e107.*

- ✅ Documenta parametri usati (bin width, resampling, ecc.)
- ✅ Valida i risultati con radiologi esperti
- ✅ Segui linee guida IBSI per standardizzazione

### 8. Le features sono riproducibili?

**Sì**, se:
- ✅ Usi stessi parametri (bin width, resampling)
- ✅ Stessa segmentazione (ROI identica)
- ✅ Stessa versione di PyRadiomics

**Attenzione:**
- ⚠️ Piccole variazioni nella segmentazione → grandi cambiamenti in alcune features
- ⚠️ Diversi scanner → possibili differenze (necessaria normalizzazione)

### 9. Posso usare PyRadiomics in ambiente clinico?

**Con cautela!**

✅ **Puoi usarlo per**:
- Ricerca retrospettiva
- Analisi esplorative
- Supporto decisionale (non sostitutivo)
- Educazione

❌ **NON usare per**:
- Decisioni cliniche autonome senza validazione
- Screening di popolazione senza approvazione regolatoria
- Sostituire il giudizio del radiologo/clinico

**Nota**: Nessun modello radiomic è attualmente approvato FDA/CE per uso clinico di routine.

### 10. Dove trovo dataset pubblici per praticare?

**Dataset pubblici annotati:**

1. **The Cancer Imaging Archive (TCIA)**
   - URL: https://www.cancerimagingarchive.net/
   - Dataset: LIDC-IDRI (noduli polmonari), TCGA (vari tumori)
   - Formato: DICOM con annotazioni

2. **Medical Segmentation Decathlon**
   - URL: http://medicaldecathlon.com/
   - 10 dataset annotati (cervello, cuore, fegato, ecc.)
   - Formato: NIfTI

3. **Grand Challenges in Biomedical Image Analysis**
   - URL: https://grand-challenge.org/
   - Varie challenge con dati annotati

4. **OpenNeuro**
   - URL: https://openneuro.org/
   - Dataset di neuroimaging (MRI)

**Come usarli:**
1. Scarica il dataset
2. Converti in formato compatibile (se necessario)
3. Verifica/crea segmentazioni
4. Applica PyRadiomics

---

## 📖 Risorse Aggiuntive {#risorse}

### Documentazione Ufficiale

- **PyRadiomics Docs**: https://pyradiomics.readthedocs.io/
- **SimpleITK**: https://simpleitk.readthedocs.io/
- **IBSI** (Image Biomarker Standardization Initiative): https://ibsi.readthedocs.io/

### Video Tutorial

- **PyRadiomics Tutorial (inglese)**: https://www.youtube.com/watch?v=...
- **3D Slicer Tutorial**: https://www.slicer.org/wiki/Documentation/Nightly/Training

### Articoli Scientifici Chiave

1. **PyRadiomics originale**:
   - van Griethuysen JJM et al. (2017). *Cancer Research*, 77(21):e104-e107.
   - DOI: 10.1158/0008-5472.CAN-17-0339

2. **Radiomica Overview**:
   - Gillies RJ et al. (2016). Radiomics: Images Are More than Pictures. *Radiology*, 278(2):563-577.
   - Lambin P et al. (2017). Radiomics: the bridge between medical imaging and personalized medicine. *Nature Reviews Clinical Oncology*, 14:749-762.

3. **Applicazioni Cliniche**:
   - Aerts HJWL et al. (2014). Decoding tumour phenotype by noninvasive imaging. *Nature Communications*, 5:4006.

### Libri

- **Radiomics and Radiogenomics** (2019) - Springer
- **Medical Image Analysis** - Atam Dhawan (2011)

### Corsi Online

- **Coursera**: "AI for Medicine" (include radiomica)
- **edX**: "Fundamentals of Biomedical Imaging"

---

## 💬 Supporto {#supporto}

### Problemi con il Codice

1. **Controlla la sezione FAQ** sopra
2. **Cerca nella documentazione**: https://pyradiomics.readthedocs.io/
3. **Apri una Issue su GitHub**: (se hai trovato un bug)

### Domande Scientifiche

- **Forum PyRadiomics**: https://discourse.slicer.org/
- **Stack Overflow**: Tag `pyradiomics`

### Contributi

Contributi sono benvenuti! Se vuoi migliorare questo materiale didattico:

1. Fork del repository
2. Crea un branch (`git checkout -b feature/miglioramento`)
3. Commit delle modifiche (`git commit -am 'Aggiunto esempio X'`)
4. Push al branch (`git push origin feature/miglioramento`)
5. Apri una Pull Request

---

## 📜 Licenza

Questo materiale didattico è rilasciato sotto licenza **MIT** - vedi file LICENSE per dettagli.

PyRadiomics è rilasciato sotto licenza **3-clause BSD**.

---

## 👨‍⚕️ Disclaimer Medico

⚠️ **IMPORTANTE**: Questo materiale è puramente **didattico ed educativo**.

- ❌ **NON** usare per decisioni cliniche reali
- ❌ **NON** sostituisce la valutazione di un medico qualificato
- ❌ I modelli e dati sono simulati/semplificati a scopo didattico

**Per uso clinico reale**, è necessaria:
- Validazione prospettica su grandi coorti
- Approvazione regolatoria (FDA, CE, AIFA)
- Integrazione in workflow clinici validati
- Supervisione di medici esperti

---

## 🙏 Ringraziamenti

Questo materiale didattico è basato su:
- **PyRadiomics** sviluppato da ricercatori di Harvard, MIT, e altri
- Dati di esempio dal **repository PyRadiomics**
- Contributi della comunità open-source

Grazie a tutti i ricercatori e sviluppatori che hanno reso possibile questo progetto!

---

## 📧 Contatti

Per domande specifiche su questo materiale didattico:
- Apri una **Issue** su GitHub
- Email: flora.amato@unina.it

---

**Buono studio! 📚🔬**

*Ultimo aggiornamento: Novembre 2025*
