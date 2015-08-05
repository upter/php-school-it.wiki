# 02. Lezione
## Programmazione Procedurale in PHP

*La lezione all'Upter è sicuramente più esaustiva e __vedere & fare__ di certo permette di seguire meglio queste dispense.*

> Una volta aver installato tutto quello che serve per lavorare iniziamo a Lavorare!!!

### Richiesta HTTP

Una Richiesta HTTP è una richiesta (**Request**) inviata da un *Client* ad un *Server*, sfrutta vari protocolli tra cui quello TCP/IP e viene instradata. Il *Server*, avendo **Apache** installato, riceve la richiesta e la elabora inviando una risposta (**Response**).
In un sito statico (dove per statico non si intendono le *animazioni*, ma è inerente a come viene elaborata la *Response* se staticamente o dinamicamente). Da qui possiamo già sezionare la *Response* che da il server:

  * **Statica** - *http://localhost/specific_file.txt* | *http://localhost/index.html* | *http://localhost/img/file.jpg*
  * **Dinamica** - *http://localhost/it/2014/titolo-articolo* | *http://localhost/about-us* | *http://localhost/img/id_file/crop_size/file.jpg*
  
> Ad ogni modo per **Statico** intendiamo che il file non viene generato via script, ma esiste e risiede in una cartella specifica del server.

Apache in Linux all'avvia ha una cartella specifica per l'indirizzo **hppt://127.0.0.1/**. La cartella in questione è: **/var/www**. E' possibile cambiare tale cartella in qualsiasi momento attraverso la creazione di Virtualhost o modificando i settaggi di Apache. I settaggi di Apache si trovano sotto **/etc/apache2** ed è necessario essere loggati come *sudo/amministratori* per "toccare" quei file.

### Configurare un VirtualHost per accogliere un nostro Progetto

Occorrono 3 semplici passaggi:
  * Creare un file in /etc/apache2/sites-availables
  * Caricare la nuova configurazione
  * Riavviare Apache2

#### Creiamo il file Apache per il nostro progetto

Il file sarà: **/etc/apache2/sites-availables/nostro_progetto.conf**
E qui sotto abbiamo un esempio generico di Configurazione.

```
<VirtualHost *:80>

    # Questo è un commento!

    Servername mioprogetto.dev
    Alias *.mioprogetto.dev
    Root /home/tuo_user/mio_progetto/public_html
    
    # In alcuni casi viene usata anche la cartella /web come in Silex
    # Root /home/tuo_user/mio_progetto/web
    
    <Directory /home/tuo_user/mio_progetto/public_html>
        
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/mio_progetto/error.log
    CustomLog ${APACHE_LOG_DIR}/mio_progetto/access.log combined
    
</VirtualHost>
```

#### Carichiamo la nuova Configurazione

Basterà andare su **Terminale**

```
sudo a2ensite nostro_progetto
```

#### Riavviamo Apache2

Basterà andare su **Terminale**

```
sudo service apache2 reload
```

### Conclusioni - Setup Prima Parte

> Per concludere nel nostro specifico caso sarà necessario quest'ultimo passaggio

Aprire il file **/etc/hosts** sempre come amministratori ed aggiungere a fine file:

```
127.0.0.1       mio_progetto.dev
192.168.1.134   mio_progetto.dev

```

> Dove per l'Ip è da considerare quello della VM che abbiamo in uso, sarà quindi obligatorio assegnare un indidizzo Ip univoco a la macchina che usiamo nel nostro progetto. Nel caso invece lavoriamo su un Pc con già Linux installato e quindi non necessitiamo di VM, sarà utile il 127.0.0.1 che altro non è che il nostro localhost.

### La programmazione procedurale e sintassi del PHP

In questa sezione vediamo brevemente la sintassi del php e la programmazione procedurale ed è suddivisa in varie sottosezioni:

  * Variabili
  * Array
  * Cicli
  * Condizioni
  * Funzioni
  * Require e Include
  * GET e POST
  
> Questa sezione può essere considerata un bignami del Php, per avere una visione ed uno studio completo su internet trovate corsi completi e completamente free che offrono una base per imparare, oltre che la Documentazione Ufficiale.

Prima di iniziare occorre creare nella nostra web directory creare un file index.php, essendo **Procedurale** non abbiamo esigenze particolari, ma solo di raggiungere via browser il file che stiamo lavorando.

#### Le Variabili

Le variabili sono dei contenitori dove salvare ed eventualmente elaborare dei valori. Iniziamo col nostro primo esempio Helloworld.

```PHP
<?php 
    // Questo è un commento, non sarà visibile e serve per migliorare la comprensione del codice
    // <?php ...tuo_script... è un tag che indica al server di elaborare ciò che segue attraverso Php, come ogni Tag va aperto e va chiuso
    
    $mia_var = "Mondo"; // creiamo la variabile e gli assegnamo il valore "Mondo"
    echo "Hello " . $mia_var; // Stampiamo a video
?>
```

A differenza di altri linguaggi più tipizzati il php è relativamente semplice se non usiamo le virgolette possiamo assegnare alla variabile un valore numerico:

```PHP
    $totale = 13;
    
    // Potrmo volerlo dividere per 2
    
    $result = $totale / 2;
    echo $result; // e stampare a video il risultato
    
    // Oppure vorremo arrotondarlo
    $result = ceil($result);
    echo $result; // e stampare a video il risultato
    
    // o addirittura concatenare il tutto e aggiungere altre operazioni che seguono le regole matematiche
    $totale = 28;
    $result = (ceil($totale / 2) * 3 - 1) / 3;

```

#### Gli Array

Gli array sono variabili che contengono molteplici dati:

```PHP

    $mydatas_sample_one = array(3, 4, 7, 8);
    $mydatas_sample_two = [3, 4, 7, 8]; // nuovo delle ultime versioni di Php, equivale alla prima riga
    $mydatas_sample_three = array(
        "my_val" => "ciao",
        "my_sec_val" => "Mondo"
        );

    // Stampare a video gli array
    echo $mydatas_sample_one; // genera errore
    echo $mydatas_sample_one[0]; // stampa 3 a video, la numerazione è crescente e parte da 0!
    echo $mydatas_sample_two[3]; // stampa 8 a video
    echo $mydatas_sample_three[0]; // genera errore, perché abbiamo dato un valore alla chiave.
    echo $mydatas_sample_three['my_sec_val'] . "! :)"; // Stamperà a video "Mondo! :)"

```

#### I Cicli

I cicli permettono di eseguire un comando molteplici volte. Vengono usati generalmente per mostrare a video tutti i valori di un array, ma anche per semplici operazioni.

```PHP

    for ($loop = 1; $loop <= 30; $loop++ ) {
        echo $loop . "<br />";
    }

```

> *for (numero_base, condizione, tipo_di_operazione)*
> **numero_base**: è un qualsiasi valore numerico da cui partire per l'iterazione del ciclo.
> **condizione**: se la condizione è vera o entro i limiti l'iterazione continua
> **tipo_di_operazione**: se utilizziamo $loop++ ad ogni ciclo verrà aggiunta una unità, se utilizziamo $loop-- verrà sottratta (**Attenzione**: i cicli possono arrivare ad essere infiniti mandando in crash la pagina web)

**Altri esempi**:

```PHP
    for ($date = 1994; $date >= 1983; $date--) {
        echo $date . ", ";
    }
    // Stamperà 1994, 1993, 1992... fino al 1983,
```

**Foreach**:
```PHP
    foreach ($mydata_sample_three as $value) {
        echo $value . " ";
    }
    // Stamperà "ciao Mondo "
    
    // Se necessitiamo di avere anche il nome della chiave
    foreach ($mydata_sample_three as $key => $value) {
        echo "La chiave: " . $key . ". E il valore: " . $value . "<br />";
    }
```

**While**
```PHP
    $value = 0;
    while ($value <= 10) {
    
        // Per non sbagliare occorre necessariamente fare a mano ciò che il for incorpora tra le parentesi. Quindi a prima di chiudere il While è necessario aggiungere una delle seguenti variabili, il risultato non cambia
        
        // $value = $value + 1; equivale a $value++;
        // $balue += 1; equivale a $value++
        $value++;
    }
```

#### Le Condizioni

Queste sono le classiche operazioni logiche che verbalmente indichiamo con Se/If e di fatto permettono di differenziare il comportamento della nostra applicazione o script

```PHP
    $var = "SI!";
    if ($var == "SI!") {
        echo "La variabile è corretta!";
    }
    
    // altrimenti non esegue nulla
    // se abbiamo necessità possiamo usare else o else if
    
    if ($var == "SI!") {
        echo "Oh..." . $var;
    } else {
        echo "Oh NO!";
    }
    
    // ma è possibile concatenare anche più opzioni
    
    if ($var == "SI!") {
        echo "Oh..." . $var;
    } elseif ($var == "Forse..") {
        echo "Il forse no!";
    } //else {
        // quest'ultimo else può essere omesso ad esempio
    //}

```

> **Attenzione**: non dimentichiamoci degli **Operatori**!

**Gli Operatori**

Nelle condizioni è possibile combinare una serie di affermazioni di tipo: "**Se** questa **var** è vera **E** altra anche usare il seguente codice **Altrimenti** usare questo altro codice".
Ma è possibile dire anche: "**Se** questa **var** è vera **O** questa altra variabile anche usare il seguente codice **Altrimenti** usare questo altro codice"

```PHP
    // if (condizione AND condizione)
    // if (condizione && condizione)
    if (3 < 5 AND 100 < 350) {
        // se sono vere tutte e due le condizioni
    } else {
        // in tutti gli altri casi
    }
    
    // if (condizione OR condizione)
    // if (condizione || condizione)
    if (3 < 5 OR 100 < 350) {
        // se solo una delle due condizioni è vera
    } elseif (3 < 5) {
        // solo nel caso di questa condizione
    }
```

> Scrivere AND o OR è uguale a scrivere && ||

**Operatori Ternari e Condizioni su una riga**

```PHP

    $mia = "Luca";
    echo ($mia == 'Luca') ? 'Ciao ' . $mia : 'Ciao a tutti';
    // stampa "Ciao Luca"
    
    $mia = "Giraffa";
    echo ($mia == 'Luca') ? 'Ciao ' . $mia : 'Ciao a tutti';
    // stampa "Ciao a tutti"
```

#### Le Funzioni

Le funzioni sono una serie di istruzioni/comandi che possiamo includere per non dover riscrivere codice ricorrentemente.

```PHP

    function my_odd_fnc($value) {
        if (is_float($value / 2)) {
            return "DISPARO!";
        }
        return "PARO!";
    }
    
    for ($num = 1; $num <= 10; $num++ ) {
        echo $num . " è " . my_odd_func($num);
    }
    
    // ma il risultato può essere salvato in una variabile
    
    $getting = my_odd_fnc(473);
    echo $getting; // Stamperà "DISPARO!"

```

> Entreremo in merito alle funzioni nella lezione inerente allo Sviluppo pensando in OOP.

#### Require e Include

Un tempo si usava includere tutte le funzioni che andavano usate ricorrentemente. Un esempio qui sotto:

```PHP
// tools.php
    function my_odd_fnc($value) {
        if (is_float($value / 2)) {
            return "DISPARO!";
        }
        return "PARO!";
    }
    
    
    $getting = my_odd_fnc(473);
    echo $getting; // Stamperà "DISPARO!"

```

```PHP
// index.php
    include 'tools.php';
    
    
    $getting = my_odd_fnc(473);
    echo $getting; // Stamperà "DISPARO!"
    
```

> Entreremo nel dettaglio di Require e Include meglio nella lezione su Composer.

#### GET e POST

Attraverso queste **Variabili Speciali** è possibile accedere ai dati inviati dall'utente.

```PHP
// index.php GET EXAMPLE
// http://127.0.0.1/index.php?page=ciao-mondo

    $page = $_GET['page']; // abbiamo salvato i dati dell'utente in una nostra variabile
    echo str_replace("-", " ", $page); // abbiamo stampato a video "ciao mondo" correggendo l'output con la funzione str_replace, ossia sostituendo tutti i trattini con spazio

```

> Per ricevere i dati da $_POST['campo_user'] necessitiamo di un Form Html, in questo modo dati sensibili non vengono salvati nella cronologia del browser. Un esempio è il Form di Login.

```HTML
<!-- login.html HTML FORM EXAMPLE -->

    <form action="index.php" method="POST">
    
        <input type="text" name="_username" /><br />
        <input type="password" name="_password" /><br />
        <input type="submit" value="Entra!" />
    </form>
```

**Il file ricevente è la index ed un esempio è mostrato qui sotto:**

```PHP
// index.php POST EXAMPLE
// http://127.0.0.1/index.php?page=ciao-mondo

    $username = $_POST['_username']; // abbiamo salvato i dati dell'utente in una nostra variabile
    echo "Ciao " . ucfirst($username); // abbiamo stampato a video

```