# Juniper Rush 2

Corsa arcade pseudo-3D in stile anni '90: Peg guida la sua Tesla Model Y Juniper rossa attraverso 5 tappe a bivio.

**Gioca:** https://mpeg76.github.io/peg-juniper-rush/ (oppure apri `index.html` nel browser).

## Novità di Juniper Rush 2
- **Supercharger con la T:** passaci sopra e la batteria torna al 100% in un colpo.
- **Hall of Fame:** se entri nei primi 5, il gioco ti chiede il nickname e puoi inviare il record con il pulsante **INVIA RECORD**.
- **Nuova radio:** tre brani originali anni '80 (Countdown Orbitale, Tigre del Sacro Monte, Salta Peg!).
- Macchie d'olio: si sbanda o si fa testacoda! Lungo la strada, i cartelloni di Varese e provincia.

## Classifica comune (records.json)
La Hall of Fame mostra i record del file [`records.json`](records.json), uguali per tutti, più quelli fatti sul proprio dispositivo (segnati con `*`).

Per aggiungere un record ricevuto con **INVIA RECORD**:
1. apri [records.json](records.json) su GitHub e clicca la matita ✏️ (*Edit this file*);
2. incolla la riga del record dentro le parentesi quadre, separando i record con una virgola:
   ```json
   {
     "records": [
       {"nick":"PEG","punti":30000,"tappa":4,"data":"07/12/2026"},
       {"nick":"LORY","punti":25000,"tappa":3,"data":"07/12/2026"}
     ]
   }
   ```
3. clicca **Commit changes**. Dopo un minuto il record è visibile a tutti.

## Comandi
- **PC:** frecce/WASD per guidare, SPAZIO boost, P pausa, M musica, R cambia radio. Joypad supportato.
- **iPhone/tablet:** in orizzontale; ◄ ► a sinistra, FRENO e BOOST a destra, accelera da sola.

Gioco amatoriale non ufficiale, fatto per divertimento in famiglia.
