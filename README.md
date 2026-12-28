# BetterBet
Crea un prototipo giocabile nel browser del mio gioco «BETTER BET!».
IL GIOCO IN UNA FRASE: sei un giocatore d'azzardo che scommette sui cavalli per superare la gara e vincere il campionato, ma nella gara sono presenti oggetti ed eventi che possono cambiarne l'esito.
VISUALE E GRAFICA: 2D visuale isometrica, tabellone grande quasi tutto lo schermo. Solo forme semplici: i cavalli sono rettangolari e di colori diversi l'uno dall'altro, le caselle senza effetti sono gialle mentre le caselle che danno le carte sono rosa, le caselle con gli effetti sono blu. La linea del tabellone è nera, il punto di partenza dei cavalli è indicato da una linea a scacchi. Niente immagini esterne. Ci sono carte rettangolari che si collocano in basso allo schermo e ogni carta al centro ha una delle forme semplici per ogni effetto meteo: la pioggia sono due linee blu, il vento una spirale verde, il sole un cerchio giallo e la notte metà cerchio celeste.
COMANDI: A e D, freccia sinistra o destra, o il puntatore del mouse per scorrere a sinistra e a destra tra le carte e si conferma cliccando con il tasto sinistro; le carte si collocano sul tabellone con il tasto sinistro; R per ricominciare la gara; ESC o P per mettere in pausa;
REGOLE:
Tutti i cavalli si spostano di una casella sul tabellone circolare ogni due secondi.
Quando i cavalli passano per una casella rosa il giocatore riceve una carta tra: pioggia, vento, sole e notte.
I cavalli corrono lungo la pista e sono distanziati lateralmente l'uno dall'altro.
Ci sono 40 caselle rettangolari nel tabellone.
Quando si passa per la casella rosa si pesca solo una carta casuale tra i 4 effetti.
Non dare nessun effetto alle carte.
si inizia senza carte
FEEDBACK: evidenzia la casella su cui il puntatore sta passando per collocare la carta scelta, quando il giocatore conferma la casella diventa per 1 secondi di rosso per poi far apparire la figura semplice presente sulla carta; in alto un contatore delle carte che si hanno.
NON AGGIUNGERE: punteggi, altri livelli, menu, musica, salvataggi.
FORMATO: un unico file index.html con HTML, CSS e JavaScript semplice nello stesso file; niente React, niente TypeScript, niente librerie esterne. Il file deve funzionare anche aperto dal disco con un doppio clic.
«Se la finestra viene ridimensionata non si deve spostare niente.»
«Se ridimensiono la finestra la partita ricomincia da capo: deve continuare da dove era.»
«Il tabellone si ridimensiona in base allo schermo.»
«Leva il comando spazio dalla selezione delle carte perché la carta scelta è automaticamente selezionata.»
«Raggruppa il mazzo circolarmente come se venissero tenute in mano.»
