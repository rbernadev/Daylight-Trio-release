# Storico versioni – Daylight Trio

Tutte le modifiche rilevanti di Daylight Trio, in ordine dalla più recente.

## 1.3.5 – 29 dicembre 2026
- **Allineamento verticale delle due righe inferiori:** la seconda riga in basso (batteria) è ora perfettamente incolonnata sullo stesso asse della prima riga (`6.80 km`) e del divisore centrale tra le due caselle sopra.

## 1.3.4 – 29 dicembre 2026
- **Righe inferiori più compatte:** nelle due righe in basso (es. `6.80 km` e `65 BATT %`) il numero e l'etichetta ora restano sempre vicini e leggibili insieme, indipendentemente dalla lunghezza del valore.
- **Icone nei cerchi ridimensionate e riposizionate:** ridotte a `16×16` e spostate leggermente più in alto dentro ciascun cerchio, così non toccano più il bordo del cerchio sottostante.
- **Icone di stato più grandi e ad alto contrasto:** ingrandite da `18×18` a `22×22` con bordo chiaro sottile e simboli più luminosi per restare nitide anche sul tema **DARK**.
- **Anteprima coerente:** corretti ora/AM, secondo fuso e dati di esempio in `anteprima.png`.

## 1.3.3 – 29 dicembre 2026
- **Data completa sempre leggibile (`GG/MM/AAAA`):** sostituita la data con il widget nativo dell'orologio, risolvendo il troncamento dell'anno (`29/12/2`) emerso sul dispositivo reale e riducendo ulteriormente gli aggiornamenti in memoria.
- **Icona meteo ridisegnata e riposizionata:** spostata all'interno del quadrante (senza più sforare sul bordo della ghiera) e inserita su un dischetto scuro coordinato con le icone di stato, così sole e nuvole risaltano bene su tutti e 4 i temi (compreso AMBER).
- **Spaziature perfezionate:** più aria tra i secondi e il cerchio centrale, giorni della settimana staccati dal cerchio superiore e pillola del giorno corrente più comoda.
- **Icone dedicate per tutte le 23 opzioni nei cerchi:** ogni metrica ora ha la propria icona (distanza, barometro, stress, SpO2, sonno, meteo, sveglia, timer, fuso, ecc.) al posto del puntino generico.

## 1.3.2 – 29 dicembre 2026
- **Always-On Display completamente gestito dal sistema:** ora anche la data (oltre a ora e batteria) viene aggiornata direttamente dall'orologio senza svegliare il codice del quadrante, con cifre leggermente più tenui per ridurre ulteriormente il consumo su schermo AMOLED.
- **Minore consumo in uso quotidiano:** il quadrante ridisegna gli elementi solo quando un valore cambia davvero, interroga il database del sonno con meno frequenza (ogni 15 minuti anziché ogni minuto) e attiva solo i sensori effettivamente scelti nelle 7 posizioni.
- **Pacchetto ottimizzato:** compressione lossless di tutte le immagini del quadrante.

## 1.3.1 – 29 dicembre 2026
- **Schermata di modifica rivista:** risolti i conflitti di sovrapposizione tra i 9 riquadri modificabili, aggiunta la distinzione visiva tra riquadro selezionato (bordo azzurro) e non selezionato (bordo grigio), sfondo chiaro per le etichette in alto e maschere forate sui riquadri.
- **Always-On Display centrato:** allineati al centro data, ora e percentuale batteria (con simbolo `%` gestito dal sistema).
- **Miglioramenti grafici e dati:** calorie sopra le 999 kcal leggibili senza tagli nei cerchi, icone di stato staccate dal bordo della ghiera, simbolo `°` attivo anche in gradi Fahrenheit, gestione più robusta dei dati assenti (`-`) e aggiornamento automatico dell'icona lunare al cambio giorno.

## 1.3.0
- Supporto per Amazfit Balance 3 e Balance 2 (display rotondo 480×480).
- Aggiunti 4 temi colore (`LCD`, `DARK`, `GREEN`, `AMBER`) e selettore del secondo fuso orario dalla modalità Modifica.
- Aggiunte 4 nuove opzioni dati (fase lunare, sveglia, timer, seconda ora) per un totale di 23 scelte in ciascuna delle 7 posizioni.
- Icone di stato in alto, icona meteo dinamica (29 condizioni), avviso rosso batteria sotto il 20%, supporto 12/24 h e unità metriche/imperiali.
