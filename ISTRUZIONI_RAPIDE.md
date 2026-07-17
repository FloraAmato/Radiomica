# 🚀 Istruzioni Rapide per Iniziare

## Per Studenti che Vogliono Iniziare SUBITO

### ⚡ Modo Più Veloce: Google Colab (CONSIGLIATO)

**Non richiede installazioni! Funziona nel browser!**

#### Passo 1: Apri Google Colab
Vai su: https://colab.research.google.com/

#### Passo 2: Carica il Notebook

**Opzione A - Da GitHub (se il repo è pubblico):**
1. In Colab, click su "File" → "Apri notebook"
2. Seleziona tab "GitHub"
3. Inserisci: `FloraAmato/MyRadiomic`
4. Scegli il notebook (inizia da `01_Introduzione_PyRadiomics.ipynb`)

**Opzione B - Carica Manualmente:**
1. Scarica il notebook dal repository (click sul file → "Download")
2. In Colab: "File" → "Carica notebook"
3. Seleziona il file `.ipynb` scaricato

#### Passo 3: Esegui!
1. Premi `Shift + Enter` per eseguire ogni cella
2. Segui le istruzioni nei commenti
3. ✅ Fatto!

---

## 📱 Link Diretti ai Notebook su Google Colab

**Clicca sui link sotto per aprire direttamente i notebook:**

### 1️⃣ Introduzione Base
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FloraAmato/MyRadiomic/blob/main/notebooks/01_Introduzione_PyRadiomics.ipynb)

**Cosa imparerai:**
- Installare PyRadiomics
- Estrarre le prime features
- Visualizzare immagini mediche
- Interpretare i risultati

**⏱️ Tempo:** 30-45 minuti

---

### 2️⃣ Caso Clinico: Nodulo Polmonare
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FloraAmato/MyRadiomic/blob/main/notebooks/02_Caso_Clinico_Nodulo_Polmonare.ipynb)

**Cosa imparerai:**
- Analizzare un nodulo polmonare (TC)
- Features di forma, intensità e texture
- Interpretazione clinica
- Confronto benigno vs maligno

**⏱️ Tempo:** 60-90 minuti

---

### 3️⃣ Machine Learning Avanzato
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FloraAmato/MyRadiomic/blob/main/notebooks/03_Analisi_Machine_Learning.ipynb)

**Cosa imparerai:**
- Preparare dataset radiomic
- Feature selection
- Addestrare modelli ML
- Valutare performance (ROC, AUC)

**⏱️ Tempo:** 90-120 minuti

---

## 💻 Per Chi Vuole Lavorare Localmente

### Installazione Rapida

```bash
# 1. Clona il repository (o scarica ZIP)
git clone https://github.com/FloraAmato/MyRadiomic.git
cd MyRadiomic

# 2. Crea ambiente virtuale (opzionale ma consigliato)
python -m venv venv
source venv/bin/activate  # macOS/Linux
# oppure
venv\Scripts\activate     # Windows

# 3. Installa dipendenze
pip install -r requirements.txt

# 4. Avvia Jupyter
jupyter notebook

# 5. Apri un notebook nel browser che si apre automaticamente
```

### Esecuzione Script Python

```bash
# Script base
cd esempi_standalone
python esempio_01_base.py

# Script avanzato
python esempio_02_avanzato.py
```

---

## ❓ Problemi Comuni

### ❌ Errore: "No module named 'radiomics'"

**Su Colab:**
- Assicurati di eseguire la cella di installazione (`!pip install pyradiomics`)
- Aspetta che finisca (vedrai un ✅)

**Localmente:**
```bash
pip install pyradiomics SimpleITK pandas
```

### ❌ Download dati fallisce

**Su Colab, esegui in una cella:**
```python
!wget https://github.com/AIM-Harvard/pyradiomics/raw/master/data/brain1_image.nrrd
!wget https://github.com/AIM-Harvard/pyradiomics/raw/master/data/brain1_label.nrrd
```

### ❌ Notebook non si apre su Colab

**Verifica:**
1. Il repository è pubblico?
2. Il percorso del notebook è corretto?
3. Prova a scaricare il notebook e caricarlo manualmente

---

## 📚 Ordine Consigliato di Studio

### Per Principianti Assoluti:
1. ✅ `01_Introduzione_PyRadiomics.ipynb`
2. ✅ `02_Caso_Clinico_Nodulo_Polmonare.ipynb`
3. ⏭️ (Opzionale) `03_Analisi_Machine_Learning.ipynb`

### Per Chi Ha Basi di Python/ML:
1. ✅ `01_Introduzione_PyRadiomics.ipynb` (veloce, per capire PyRadiomics)
2. ✅ `03_Analisi_Machine_Learning.ipynb`
3. ✅ `02_Caso_Clinico_Nodulo_Polmonare.ipynb` (per interpretazione clinica)

### Per Chi Vuole Solo Estrarre Features:
1. ✅ `esempio_01_base.py` (script Python)
2. ✅ `01_Introduzione_PyRadiomics.ipynb` (per dettagli)

---

## 🎯 Obiettivi di Apprendimento

### Dopo il Notebook 1, saprai:
- ✅ Cos'è la radiomica
- ✅ Come installare PyRadiomics
- ✅ Come estrarre features base
- ✅ Come interpretare i risultati principali

### Dopo il Notebook 2, saprai:
- ✅ Analizzare un caso clinico reale
- ✅ Interpretare features in contesto medico
- ✅ Comprendere limiti e best practices
- ✅ Collegare radiomica a pratica clinica

### Dopo il Notebook 3, saprai:
- ✅ Preparare dataset per ML
- ✅ Selezionare features importanti
- ✅ Addestrare e valutare modelli
- ✅ Interpretare performance cliniche

---

## 💡 Suggerimenti per lo Studio

### ⏱️ Gestione del Tempo

**Se hai 1 ora:**
- Fai il Notebook 1 completo
- Prendi appunti sulle features principali

**Se hai 2-3 ore:**
- Notebook 1 (45 min)
- Notebook 2 fino a "Estrazione Features" (60 min)
- Pausa 15 min
- Completa Notebook 2

**Se hai una giornata:**
- Tutti e 3 i notebook in ordine
- Prova a modificare parametri e sperimenta
- Esegui anche gli script Python

### 📝 Come Prendere Appunti

**Crea un documento con:**
1. **Definizioni chiave**:
   - Radiomica, features, ROI, GLCM, ecc.

2. **Features importanti**:
   - Nome, significato, interpretazione clinica

3. **Codice utile**:
   - Snippet che potrai riutilizzare

4. **Domande**:
   - Appunti su concetti da approfondire

### 👥 Studio di Gruppo

**Suggerimenti:**
- Dividetevi i notebook (uno per persona)
- Presentate i concetti chiave ai compagni
- Discutete interpretazioni cliniche
- Fate esercizi pratici insieme

---

## 🆘 Serve Aiuto?

### 1. Controlla il README principale
File `README.md` ha FAQ dettagliate

### 2. Documentazione Ufficiale
https://pyradiomics.readthedocs.io/

### 3. Forum e Community
- Forum PyRadiomics: https://discourse.slicer.org/
- Stack Overflow: tag `pyradiomics`

### 4. Apri una Issue su GitHub
Se trovi errori nel codice o nei tutorial

---

## ✅ Checklist Prima di Iniziare

- [ ] Ho un account Google (per Colab) OPPURE Python installato localmente
- [ ] Ho letto questo file
- [ ] Ho scelto da quale notebook iniziare
- [ ] Ho almeno 30 minuti di tempo senza interruzioni
- [ ] Ho carta e penna per prendere appunti (opzionale)

**Se hai spuntato tutto, sei pronto! 🚀**

---

## 🎓 Dopo il Tutorial

### Prossimi Passi:

1. **Applica a Dati Reali**
   - Scarica dataset pubblici (vedi README)
   - Analizza immagini del tuo ospedale/università (con permessi!)

2. **Approfondisci**
   - Leggi articoli scientifici (vedi sezione Risorse in README)
   - Esplora documentazione avanzata

3. **Progetti**
   - Usa radiomica per tesi o progetto di ricerca
   - Partecipa a challenge (Grand Challenges)

4. **Condividi**
   - Insegna ad altri studenti
   - Contribuisci a questo repository

---

**Buono studio! 📚✨**

*Per domande: apri una Issue su GitHub*

---

*Ultimo aggiornamento: Novembre 2024*
