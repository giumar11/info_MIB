# Analisi criticità indirizzamento servizi sociosanitari Italia

Questo repository contiene un'analisi dei problemi di indirizzamento in ambito sociosanitario in Italia. L'obiettivo è fornire una base di dati strutturata per lo sviluppo di strumenti informativi in grado di navigare queste informazioni.

Il progetto si basa su fonti dati istituzionali pubbliche e aggiornate, tra cui ISTAT, Ministero della Salute, Istituto Superiore di Sanità (ISS), AGENAS, AIFA e Orphanet.

---

## Catalogo fonti machine-readable

Il file `sources_catalog.csv` nella root del repository contiene un catalogo strutturato di tutte le fonti dati con i seguenti campi:

| Campo | Descrizione |
|-------|-------------|
| `source_id` | Identificativo univoco della fonte |
| `title` | Titolo della fonte |
| `owner` | Ente proprietario |
| `category` | Categoria (governance, finance, reform, international, etc.) |
| `url` | URL di accesso |
| `license` | Licenza d'uso |
| `update_frequency` | Frequenza di aggiornamento |
| `geography` | Copertura geografica |
| `granularity` | Livello di dettaglio (national, regional, hospital, etc.) |
| `file_paths_in_repo` | Percorsi dei file nel repository |
| `last_checked` | Data ultimo controllo |

---

## Sezione 1: Governance e performance SSN

### A) Open data del SSN

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **dati.salute.gov.it** | Portale Open Data Ministero della Salute con dataset normalizzati | https://www.dati.salute.gov.it/ |
| **SDO - Dimissioni Ospedaliere** | Dataset su ricoveri per età, sesso, tipologia | `datasets/raw/ministero_salute/` |

### B) Esiti e performance (PNE)

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **AGENAS - Programma Nazionale Esiti** | Indicatori di esito, processo e volume per struttura ospedaliera | https://pne.agenas.it/ |

**Percorso:** `datasets/raw/governance/pne/`

### C) LEA e nuovo sistema di garanzia

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **Monitoraggio LEA / NSG** | KPI istituzionali per accountability e qualità minima regionale | https://www.salute.gov.it/portale/lea/ |

**Percorso:** `datasets/raw/governance/lea_nsg/`

### D) Liste d'attesa (PNGLA)

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **Piano Nazionale Gestione Liste Attesa** | Monitoraggio tempi di attesa per prestazioni ambulatoriali e ricoveri | https://pnla.agenas.it/ |

**Percorso:** `datasets/raw/governance/pngla/`

### E) Appropriatezza prescrittiva

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **DM 9/12/2015** Decreto Lorenzin | Condizioni di erogabilità e indicazioni di appropriatezza prescrittiva (203 prestazioni) | https://www.gazzettaufficiale.it/eli/id/2016/01/20/16A00398/sg |
| **DL 73/2024 + L. 107/2024** Decreto Schillaci | PNLA, CUP unico, quesito diagnostico ICD-9-CM in ricetta | https://www.gazzettaufficiale.it/eli/id/2024/06/07/24G00091/sg |
| **DGR Puglia 479/2014 + 735/2019** | Linee guida RAO e PRGLA Regione Puglia | https://www.sanita.puglia.it/ |
| **AReSS Puglia — AI LLaMA 3.1** | Studio su 17.000 prescrizioni: 38,9% appropriate, 43% inappropriate | https://press.regione.puglia.it/-/aress-puglia-un-algoritmo-ai-per-migliorare-l-appropriatezza-delle-prescrizioni-di-esami-diagnostici |
| **SNLG — ISS** | Sistema Nazionale Linee Guida (riferimento appropriatezza clinica) | https://www.iss.it/snlg |

**Percorso:** `datasets/raw/appropriatezza/` (con sotto-cartelle `ministero_salute/`, `regione_puglia/`, `iss/`, `aress_puglia/`)
**Catalogo JSON:** `datasets/raw/appropriatezza/documenti_primari.json`

---

## Sezione 2: Finanza del SSN

### E) OpenBDAP - Finanza enti SSN

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **OpenBDAP (RGS/MEF)** | Dati di bilancio e spesa degli enti del SSN, conto economico consolidato | https://openbdap.rgs.mef.gov.it/ |

**Percorso:** `datasets/raw/finanza/openbdap/`

### F) Spesa farmaceutica (OsMed)

| Fonte | Descrizione | URL |
|-------|-------------|-----|
| **AIFA - OsMed** | Monitoraggio spesa farmaceutica nazionale e regionale, aderenza terapie | https://www.aifa.gov.it/osmed |

**Percorso:** `datasets/raw/finanza/osmed/`

---

## Sezione 3: Riforme strutturali

### G) DM 77/2022 - Assistenza territoriale

| Elemento | Descrizione |
|----------|-------------|
| **Case della Comunità** | Hub per l'assistenza primaria |
| **Ospedali di Comunità** | Degenza breve a bassa intensità |
| **COT** | Centrali Operative Territoriali |
| **IFeC** | Infermiere di Famiglia e Comunità (1 ogni 3.000 abitanti) |

**Percorso:** `datasets/raw/riforme/dm77_2022/`

### H) PNRR Missione 6 - Salute

| Componente | Budget | Obiettivi |
|------------|--------|-----------|
| **M6C1** - Reti di prossimità | 7 mld € | 1.350 CdC, 400 OdC, 600 COT, Telemedicina |
| **M6C2** - Innovazione | 8,63 mld € | Ammodernamento tecnologico, FSE, Ricerca |

**Percorso:** `datasets/raw/riforme/pnrr_m6/`

### I) DM 70/2015 - Standard Ospedalieri

| Standard | Valore |
|----------|--------|
| Posti letto | 3,7 per 1.000 abitanti |
| Tasso ospedalizzazione | 160 per 1.000 abitanti |
| Volumi minimi | Soglie per procedure complesse |

**Percorso:** `datasets/raw/riforme/dm70_2015/`

---

## Sezione 4: Comparatori internazionali

| Fonte | Descrizione | Copertura | URL |
|-------|-------------|-----------|-----|
| **OECD Health Statistics** | Database comparativo sistemi sanitari OECD | 38 paesi | https://stats.oecd.org/ |
| **Eurostat SHA 2011** | Statistiche sanitarie armonizzate UE | 27 paesi UE | https://ec.europa.eu/eurostat/ |
| **WHO GHED** | Global Health Expenditure Database | 194 paesi | https://apps.who.int/nha/database |
| **KFF Employer Health Benefits** | Survey assicurazioni sanitarie USA | USA | https://www.kff.org/ |
| **Commonwealth Fund Mirror Mirror** | Confronto performance 10 sistemi sanitari | 10 paesi | https://www.commonwealthfund.org/ |

**Percorso:** `datasets/raw/internazionale/`

---

## Sezione 5: Criticità sistema sanitario

Questa sezione contiene report e analisi sulle principali problematiche del SSN italiano.

**Tematiche:**
- Carenza di personale medico e infermieristico
- Liste d'attesa e rinuncia alle cure
- Spesa sanitaria out-of-pocket e privatizzazione
- Welfare sanitario e fondi integrativi
- Performance e disuguaglianze regionali

**Fonti principali:**

| Fonte | Descrizione | Percorso |
|-------|-------------|----------|
| **Fondazione GIMBE** | Rapporti annuali sul SSN | `datasets/raw/gimbe/` |
| **Osservatorio sulla Salute** | Rapporto annuale regioni | `datasets/raw/osservatorio_salute/` |
| **CENSIS** | Rapporto annuale sanità | Link in catalogo |
| **CREA Sanità** | Performance regionali | Link in catalogo |
| **Corte dei Conti** | Relazione sulla gestione finanziaria | Link in catalogo |

**Documentazione:** `docs/sistema_sanitario/CATALOGO_FONTI.md`

---

## Sezione 6: Patologie a elevata complessità

### Metodologia

Per stimare quali patologie richiedano il consulto del maggior numero di specialisti, abbiamo utilizzato un approccio basato su **indicatori proxy**:

1. **Malattie rare**: Odissea diagnostica e necessità di centri di riferimento
2. **Patologie oncologiche**: Team multidisciplinare (GOM/MDT)
3. **Multimorbidità anziani**: Gestione coordinata 3+ patologie croniche
4. **Patologie croniche complesse**: Coinvolgimento multi-organo

### Fonti dati patologie

| Fonte | Dataset | Anno | Formato |
|-------|---------|------|---------|
| **Orphanet** | Epidemiologia 6.443 malattie rare | 2025 | XML |
| **Ministero Salute** | Rapporto SDO | 2023 | PDF, XLSX |
| **ISTAT** | Health for All (4.000 indicatori) | 2025 | DBF |
| **ISS** | Sorveglianza PASSI | Vari | Web/PDF |
| **UNIAMO** | Report malattie rare | 2024 | PDF |

**Percorso:** `datasets/raw/` e `datasets/processed/`

---

## Sezione 7: Settore assicurativo (ANIA)

| Fonte | Descrizione | Percorso |
|-------|-------------|----------|
| **ANIA** | Report annuali "L'Assicurazione Italiana", appendici statistiche e dossier tematici (welfare e salute integrativa, RC Auto, LTC) | `datasets/raw/ania/` |

Il settore assicurativo è parte del welfare sanitario integrativo; i dati ANIA
completano le fonti SSN sulla spesa sanitaria privata intermediata.
Download originali: `python3 scripts/download_ania_pdfs.py`.

---

## Pipeline di enrichment schedulate

Le pipeline di arricchimento girano **ogni giorno** per tutte le categorie di
documenti del repository. L'orchestratore è `scripts/run_enrichment.py`:

```bash
python3 scripts/run_enrichment.py --list                  # elenca le categorie
python3 scripts/run_enrichment.py --all                   # esegue tutte le categorie
python3 scripts/run_enrichment.py --category ania         # una sola categoria
python3 scripts/run_enrichment.py --all --dry-run         # anteprima dei comandi
```

Per ogni categoria la pipeline scarica i **documenti/dataset originali** (PDF,
XML, CSV) e rigenera gli estratti elaborati. La schedulazione giornaliera è in
`.github/workflows/daily-enrichment.yml` (cron `0 5 * * *`), che apre una Pull
Request con gli aggiornamenti. Il controllo aggiornamenti delle fonti resta
disponibile anche via `scripts/scheduler_check_updates.py`.

Categorie coperte: sources_monitor, gimbe, pdta, ania, scientific_reports
(ONS/società scientifiche/OASI/AIFA), sdo_ministero, malattie_rare (Orphadata),
istat_hfa, migration.

---

## Struttura repository

```
info_MIB/
├── sources_catalog.csv          # Catalogo machine-readable fonti
├── README.md
├── datasets/
│   ├── raw/
│   │   ├── governance/          # PNE, LEA, PNGLA
│   │   ├── finanza/             # OpenBDAP, OsMed
│   │   ├── riforme/             # DM 77, PNRR M6, DM 70
│   │   ├── internazionale/      # OECD, Eurostat, WHO
│   │   ├── ministero_salute/    # SDO, Open Data
│   │   ├── gimbe/               # Rapporti GIMBE
│   │   ├── istat/               # Health for All, EHIS
│   │   ├── ania/                # Report ANIA (assicurativo)
│   │   └── sistema_sanitario/   # Report criticità
│   └── processed/               # Dataset elaborati (JSON, CSV)
├── docs/
│   ├── sistema_sanitario/       # Catalogo fonti criticità
│   └── FONTI_DATI.md
├── .github/workflows/          # Pipeline di enrichment schedulate
└── scripts/                     # Script Python elaborazione
```

---

## Data dictionary

Per i dataset core sono disponibili dizionari dati dettagliati:

- `datasets/raw/ministero_salute/DATA_DICTIONARY.md` - SDO
- `datasets/raw/governance/pne/DATA_DICTIONARY.md` - PNE

---

## Licenza e disclaimer

I contenuti, le analisi e le elaborazioni presenti in questo repository sono proprietà intellettuale di **Geen.ai SRL**. Tutti i diritti riservati.

Le fonti dati utilizzate sono soggette alle rispettive licenze indicate nel file `sources_catalog.csv`.

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/giumar11/info_MIB)
