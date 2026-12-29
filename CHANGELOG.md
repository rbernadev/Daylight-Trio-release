# Storico versioni – Daylight Trio

Tutte le modifiche rilevanti di Daylight Trio, in ordine dalla più recente.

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
