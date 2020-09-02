# Riflessioni

Ho portato avanti questo progetto, praticamente da solo, sino ad un livello di usabilità tale da renderlo paragonabile a nomi che non osavo manco sollecitare, systemback fra tutti, refracta da cui ho preso tutto quel che ho potuto, mx-snapshot e, naturalmente il rimpianto remastersys.

Ho aggiunto anche del mio, naturalmente, così se la massima parte degli script bash ed il file di configurazione sono stati presi da refracta, il fatto di utilizzarli con typescript e oclif-dev è naturalmente il mio, anche utilizzare overlayfs al posto della copia del filesystem di origine è nata qua. 

Ultimamente grazie alla collaborazione con ufficiozero ed ai buoni uffici di fconidi che mi ha indicato a loro è uscita su una nota rivista italiana[Linux Freedom](https://www.lffl.org/2020/09/distro-made-in-italy-ufficio-zero-tropea-3-0.html) un articolo in cui di parla anche di del nuovo rilascio di ufficiozero ed anche di questo lavoro. E mi ha fatto enorme piacere!

Niente, però in confronto alla sorpresa dei brasiliani che, rintanati in casa per le note problematiche, ad un certo punto si sono ritrovati su [SempreUPdate](https://sempreupdate.com.br/penguins-eggs-utilitario-para-criar-sua-propria-distribuicao-linux/) e si sono buttati a capofitto per un mesetto.

Le istruzioni per l'uso, il manuale utente lo trovate (qua)[https://penguins-eggs.net/book/italiano.html], in questa pagina vorrei dare le linee guida per prendere una distro tutto sommato amichevole come Debian buster cinnamon e customizzarla a piacimento. Farla vostra insomma.

Sarò breve, serviranno alcune conoscenze ma l'effetto è assicurato!

## Scaricare la iso originale di Debian

Manco a dirlo, o via [torrent](https://cdimage.debian.org/debian-cd/current-live/amd64/bt-hybrid/debian-live-10.5.0-amd64-cinnamon.iso.torrent)  (preferibile) o via [htts](https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/), scaricate da Debian l'edizione debian-live-10.5.0-amd64-cinnamon.iso

## Installate la ISO
L'installazione di Debian è diventata semplice da tempo, con calamares anche di più. Si tratta di inserire il disco, avanti, avanti, avanti... Avendo però cura di usare o una macchina virtuale o un computer sul quale potete, come dire "giocare" senza far danni.

## Scaricare penguins-eggs
Anche qua, alla fine non ci vuole molto, basta andare su sourceforge.com, cercare penguins-eggs, e cercare la cartella file, quindi packages-deb. Si fa ancora prima con un link, per cui basta cliccare [qua](https://sourceforge.net/projects/penguins-eggs/files/packages-deb/).

```artisan@buster:~$ sudo apt install spice-vdagent gnome-terminal bleachbit openssh-client```

Scaricate da sourc
