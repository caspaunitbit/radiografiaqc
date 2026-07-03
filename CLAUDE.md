# Radiografia QC — Memoria di progetto

## Scopo del progetto

Creare, per uso interno del reparto IT di QC Terme, una mappatura completa dell'infrastruttura informatica dei centri termali del gruppo. Il progetto nasce per dare all'IT interno uno strumento unico che mostri:

1. **Schema visuale** dell'infrastruttura di rete di un centro (diagramma draw.io).
2. **Inventario dettagliato** di ogni asset (Excel), sistema per sistema: PC/workstation, rete, telefonia, WiFi, videosorveglianza, server/storage, stampanti, software/licenze, fornitori.

Il centro attualmente in lavorazione è **QC Terme Salsomaggiore**. La struttura è pensata per essere replicabile su altri centri del gruppo in futuro.

## Struttura delle cartelle

- `CLAUDE.md` — questo file, memoria generale del progetto (unico, condiviso da tutti i centri).
- `<Centro>/` — una cartella per ogni centro termale (es. `Salsomaggiore/`), con al suo interno:
  - `Input/` — dati grezzi forniti dall'utente per quel centro (planimetrie, elenchi asset esistenti, IP plan, contratti fornitori, export da altri sistemi). Claude legge da qui per costruire/aggiornare schema e inventario. Contiene un `README.md` con l'elenco di cosa caricare.
  - `Output/` — deliverable finali per quel centro:
    - `Schema_Infrastruttura_IT_<Centro>.drawio` — schema di rete (aprire con draw.io / diagrams.net).
    - `Inventario_Asset_IT_<Centro>.xlsx` — inventario dettagliato asset.

Il centro attualmente attivo è **Salsomaggiore** (`Salsomaggiore/Input/`, `Salsomaggiore/Output/`). Per aggiungere un nuovo centro, replicare la stessa struttura `<Centro>/Input/` + `<Centro>/Output/`.

## Stato dei dati

Al momento è stata creata solo la base del progetto (questo file + struttura cartelle Input/Output per Salsomaggiore). Schema draw.io e inventario Excel non sono ancora stati generati: verranno costruiti a partire dai dati reali che l'utente caricherà in `Salsomaggiore/Input/`, per evitare di partire da dati inventati/placeholder.

## Convenzioni

- Lingua di lavoro: italiano.
- Nomi file: `<TipoDocumento>_<Centro>.<estensione>`, senza spazi negli identificativi tecnici.
- Ogni asset in Excel deve avere: categoria, ubicazione, marca/modello, seriale, IP/MAC (se applicabile), stato, fornitore, note.
- Il diagramma draw.io userà un layout a livelli: WAN/Internet in alto, poi firewall, core switch, VLAN dedicate (LAN uffici, WiFi ospiti, WiFi staff, VoIP, videosorveglianza, gestionale/PMS), quindi switch di accesso per area fisica e dispositivi terminali.

## Come continuare il lavoro

Quando l'utente carica file in `Salsomaggiore/Input/`, usarli per generare in `Salsomaggiore/Output/`:
- lo schema draw.io con topologia e IP reali;
- l'inventario Excel con le righe asset compilate con dati reali.

Se si passa a un nuovo centro, creare `<Centro>/Input/` (con README) e `<Centro>/Output/`, e chiedere planimetria + un elenco asset esistente (anche parziale) prima di generare i deliverable.
