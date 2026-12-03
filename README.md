# StreamBox

**StreamBox è un’app per guardare film, serie TV e canali in diretta sul televisore con un Raspberry Pi 3 B+.** Si avvia dalla microSD e apre direttamente un’interfaccia pensata per la TV. Con un televisore compatibile HDMI-CEC puoi navigare e controllare la riproduzione con il suo telecomando.

## Cosa puoi fare

- **Esplorare film e serie** per raccolte, cercare un titolo e consultare le novità delle piattaforme.
- **Scoprire titoli in evidenza** nel carosello «Da vedere ora» sulla home.
- **Guardare la TV in diretta** dalla sezione dedicata.
- **Gestire la visione** con pausa, avanzamento, scelta di audio e sottotitoli quando disponibili. Puoi salvare titoli in videoteca e riprendere la visione dal punto in cui l’hai lasciata.

Per lo streaming serve una connessione a Internet. Cataloghi e disponibilità dipendono dalle fonti.

## Scarica l’anteprima

- [Scarica l’anteprima 2 (.img.xz, 1,12 GB)](https://github.com/Geronimo-pippo/streambox-downloads/releases/download/v1.1.0-preview.2/streambox-pi3b-plus-public-20261202.img.xz)
- [Note e checksum SHA-256 dell’anteprima 2](https://github.com/Geronimo-pippo/streambox-downloads/releases/tag/v1.1.0-preview.2)
- [Tutte le Release](https://github.com/Geronimo-pippo/streambox-downloads/releases)

## Installazione su microSD

1. Scarica il file `.img.xz` dalla Release. In Raspberry Pi Imager puoi selezionarlo direttamente, senza decomprimerlo.
2. Inserisci nel computer una microSD da almeno **8 GB** (consigliati 16 GB). Salva prima i dati che vuoi conservare: **la scrittura cancella la scheda**.
3. Apri [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Nella scelta del sistema operativo seleziona **Usa immagine personalizzata** (*Use custom*), poi apri il file `.img.xz`.
4. Seleziona la microSD come destinazione. Controlla il nome e la capacità del dispositivo, avvia la scrittura e attendi che Imager finisca anche la verifica.
5. Espelli la scheda, inseriscila nel Raspberry spento e collega HDMI e alimentazione. Attendi che compaia la home di StreamBox.

Per configurare il Wi-Fi, apri **Impostazioni → Rete Ethernet e Wi-Fi → Cerca reti Wi-Fi**. Per le limitazioni dell’anteprima, consulta le note della Release scelta.

## Sostieni StreamBox

StreamBox è gratuito. Se ti è utile e vuoi contribuire al suo sviluppo, puoi lasciare una donazione volontaria.

**Indirizzo di ricezione (rete Bitcoin):**

`bc1qsgh2qea8xcw3ah9r4aju3jhyxlnk6m4kdy29xn`

![QR code per donare a StreamBox sulla rete Bitcoin](assets/donazioni-bitcoin.png)
