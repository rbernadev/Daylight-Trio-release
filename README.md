<div align="center">

# Daylight Trio

Quadrante LCD digitale con 3 indicatori circolari per **Amazfit Balance 3** e **Amazfit Balance 2** (<!-- version:start -->v1.3.9<!-- version:end -->).

</div>

---

<!-- install:start -->
<div align="center">

## Installazione tramite QR Code

**Amazfit Balance 3 e Amazfit Balance 2 · v1.3.9**

<img src="https://raw.githubusercontent.com/rbernadev/Daylight-Trio-release/main/install/qr.png" width="320" alt="QR code di installazione Daylight Trio">

**[Scarica `daylight_trio.zpk`](https://raw.githubusercontent.com/rbernadev/Daylight-Trio-release/main/install/daylight_trio.zpk)**

</div>

1. Apri l'app **Zepp** sul telefono, vai in **Profilo → Impostazioni → Informazioni** e tocca **7 volte** il logo Zepp per attivare la *Modalità sviluppatore*.
2. Torna su **Profilo → il tuo orologio → Modalità sviluppatore → Scansiona**.
3. Inquadra il QR qui sopra (aperto su un PC, tablet o un altro schermo) e conferma.

<details>
<summary>Hai un <strong>Amazfit Balance (1ª generazione)</strong>? Apri il QR dedicato</summary>

<div align="center">

<img src="https://raw.githubusercontent.com/rbernadev/Daylight-Trio-release/main/install/qr_balance1.png" width="250" alt="QR code Daylight Trio per Amazfit Balance 1ª generazione">

[Scarica `daylight_trio_balance1.zpk`](https://raw.githubusercontent.com/rbernadev/Daylight-Trio-release/main/install/daylight_trio_balance1.zpk)

</div>

</details>
<!-- install:end -->

---

## Com'è fatto il quadrante

<div align="center">

<img src="images/schermata_principale.png" width="760" alt="Mappa del quadrante principale di Daylight Trio">

</div>

1. **Arco Sonno (in alto, verde):** riempimento proporzionale al punteggio del sonno (`0–100`), accanto alla luna sulla ghiera.
2. **Meteo e temperatura:** icona meteo dinamica (29 condizioni) con temperatura in `°C` o `°F` in base alle impostazioni dell'orologio.
3. **Data (`GG/MM/AAAA`, `MM/GG/AAAA` o `AAAA/MM/GG`):** segue automaticamente il formato di sistema; toccandola dalla schermata *Modifica* scegli fuso o città della seconda ora.
4. **Giorno della settimana:** il giorno corrente è evidenziato nella lingua dell'orologio.
5. **Ora, secondi e `AM`/`PM`:** cifre LCD grandi; `AM`/`PM` compare solo se usi il formato 12 ore. Dalla schermata *Modifica*, toccando l'ora cambi il tema colore.
6. **4 caselle in basso:** 2 caselle centrali e 2 righe inferiori configurabili con qualsiasi dato tra i 23 disponibili.
7. **Arco Batteria (in basso, blu):** segue la carica residua accanto al fulmine e diventa **rosso** sotto il 20%.
8. **4 icone di stato:** restano nascoste quando non servono e compaiono solo se quello stato è attivo.
9. **3 indicatori circolari a destra:** personalizzabili tra i 23 dati; per quelli con un obiettivo o una percentuale (passi, calorie, battito, ore in piedi, batteria, sonno, stress, SpO2, PAI, fase lunare) si riempie anche l'arco attorno al cerchio.

---

## I 4 temi

Puoi passare in qualsiasi momento tra **LCD**, **DARK**, **GREEN** e **AMBER** direttamente dall'orologio. Se vuoi massimizzare la durata della batteria su schermo AMOLED, **DARK** è il più sobrio nei consumi.

<div align="center">

<img src="anteprima.png" width="540" alt="Anteprima dei 4 temi: LCD, DARK, GREEN e AMBER">

</div>

---

## Fasi lunari

Scegliendo **LUNA** in un cerchio o in una casella vedi insieme tre indicazioni:

<div align="center">

<img src="images/fasi_lunari.png" width="760" alt="Le 8 fasi lunari di Daylight Trio">

</div>

- **Icona** (nei cerchi): una delle 8 fasi da Luna Nuova a Luna Piena.
- **Percentuale (`0%–100%`):** porzione di luna illuminata quel giorno (e arco riempito in proporzione).
- **Segno `+` o `-` (`LUNA+ %` / `LUNA- %`):** `+` indica luna crescente (da Nuova a Piena), `-` indica luna calante (da Piena a Nuova).

---

## Icone di stato e batteria scarica

Le 4 icone in alto a destra si accendono solo quando lo stato corrispondente è attivo:

<div align="center">

<img src="images/batteria_e_stato.png" width="760" alt="Icone di stato e avviso rosso batteria sotto il 20%">

</div>

- **Bluetooth rosso:** l'orologio ha perso la connessione con il telefono (o il Bluetooth del telefono è spento). Ora, passi, battito, barometro, sveglia, fase lunare e seconda ora continuano a funzionare da soli; il meteo invece si aggiorna appena il telefono torna connesso.
- **Luna viola:** modalità *Non disturbare* attiva.
- **Sveglia gialla:** almeno una sveglia impostata e attiva sull'orologio.
- **Lucchetto bianco:** blocco schermo attivo.
- **Batteria sotto il 20%:** l'arco sulla ghiera, le cifre e l'etichetta della batteria diventano automaticamente **rossi**.

---

## Meteo e seconda ora

<div align="center">

<img src="images/meteo_icone.png" width="760" alt="Esempi di icone meteo di Daylight Trio">

</div>

L'icona meteo cambia in base alle 29 condizioni trasmesse dall'app Zepp (sole, nuvoloso, coperto, pioggia, temporale, neve, nebbia e varianti notturne). Se vedi `?` o `-`, apri l'app Zepp sul telefono per sincronizzare il meteo.

Per la **seconda ora** (`FUSO 2`), imposta prima lo scarto UTC (`UTC-10` … `UTC+12`, compresi `UTC+3.5` e `UTC+5.5`) oppure una delle **12 città con ora legale automatica** (`NYC`, `LAX`, `CHI`, `LON`, `ROM`, `ATH`, `DXB`, `DEL`, `SIN`, `TYO`, `SYD`, `AKL`) toccando l'area della data in *Modifica*, poi assegna `FUSO 2` a una delle 7 posizioni.

---

## Come si personalizza

Tieni premuto sul quadrante e tocca **Modifica**.

<div align="center">

<img src="images/schermata_modifica.png" width="320" alt="Schermata di modifica con le 9 zone selezionabili">

</div>

Il riquadro selezionato ha il **bordo azzurro** (gli altri hanno un bordo grigio) e in alto compare il nome della voce scelta. Ruota la corona o scorri per cambiare opzione, poi conferma:

- **Area ora:** tema (`LCD`, `DARK`, `GREEN`, `AMBER`).
- **Area data:** fuso orario o città della seconda ora (`UTC-10` … `UTC+12` + 12 città con DST automatico).
- **3 cerchi e 4 caselle in basso:** qualsiasi dato tra i **23** qui sotto.

**Salute e attività:** battito (`BPM`), passi, calorie (`kcal`), distanza (`km`/`mi`), stress, `SpO2 %`, punteggio sonno, PAI, ore in piedi, piani saliti.
**Meteo e ambiente:** temperatura, umidità (`%`), indice UV, vento, alba, tramonto, altitudine (`m`/`ft`), pressione (`hPa`), fase lunare.
**Orologio e utilità:** batteria (`%`), prossima sveglia, timer, seconda ora (`FUSO 2`).

---

## Always-On Display

Quando lo schermo va in risparmio energetico, il quadrante passa su fondo nero puro AMOLED con **data**, **ora** e **batteria** centrati. Tutti e tre gli elementi sono gestiti direttamente dal sistema con pochissimi pixel accesi, così da limitare al massimo il consumo e proteggere lo schermo.

<div align="center">

<img src="images/schermata_aod.png" width="300" alt="Schermata Always-On Display di Daylight Trio">

</div>

---

## Lingue e unità

Il quadrante segue in automatico le impostazioni dell'orologio:
- **Lingue:** italiano, inglese, spagnolo, francese, tedesco, portoghese (le altre lingue usano l'inglese).
- **Ora e misure:** formato `12/24 h` con `AM`/`PM` automatico, `km`/`mi`, `m`/`ft`, `°C`/`°F`.

---

## Domande frequenti

**Perché in una casella compare `-`?**
Quel sensore non ha ancora una lettura recente (es. battito, SpO2, stress o sonno) oppure il meteo deve risincronizzarsi con l'app Zepp.

**La seconda ora segue l'ora legale?**
Sì scegliendo una delle **12 città** in fondo al menu fusi (`NYC DST`, `ROM DST`, `LON DST`, `SYD DST`, ecc.); gli scarti `UTC` fissi invece non cambiano automaticamente.

**Attivare la Modalità sviluppatore nell'app Zepp comporta rischi?**
No, è il meccanismo previsto da Zepp per installare quadranti via QR fuori dallo store. Dopo l'installazione il quadrante si comporta come uno di serie.

---

## Novità e storico versioni

### Ultime novità (v1.3.9)
- **Tocco prolungato per la Modifica anche sopra i cerchi (in prova):** le zone toccabili usano il widget nativo del sistema, così la pressione prolungata dovrebbe aprire la *Modifica* ovunque (tranne sul riquadro `FUSO 2`).
- **Tocco rapido su tutti i 7 slot:** toccando i 3 cerchi o le 4 caselle si apre l'app di sistema corrispondente (`FUSO 2` apre l'Orologio mondiale).
- **Versione in modalità Modifica:** entrando in *Modifica* compare in piccolo il numero di versione installato (es. `v1.3.9`) tra la data e l'ora, invisibile sul quadrante normale e in AOD.
- **Always-On Display isolato:** in modalità AOD girano solo i widget nativi di data, ora e batteria, senza sensori né timer JS.
- **36 scelte per la seconda ora:** 24 scarti UTC (`UTC-10` … `UTC+12`) più 12 città con ora legale automatica (`NYC`, `LON`, `ROM`, `TYO`, `SYD`, ecc.), preservando i fusi già salvati.
- **Formato data automatico, distanza oltre 100 a 1 decimale, riquadri Modifica riallineati e misure Stress/SpO2 fresche.**

Leggi lo storico completo in **[CHANGELOG.md](CHANGELOG.md)** oppure scarica i pacchetti dalle **[Release](https://github.com/rbernadev/Daylight-Trio-release/releases)**.
