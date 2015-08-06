# 03. Lezione
## Capire Composer e Packagist

*La lezione all'Upter è sicuramente più esaustiva e __vedere & fare__ di certo permette di seguire meglio queste dispense.*

### Cosa è Composer

Composer è un programma che permette di impostare un progetto e scaricare tutte le dipendenze delle librerie software di cui necessitiamo per il progetto.

Generalmente è possibile effettuare determinate operazioni col Php, ma attraverso una libreria avremo degli strumenti che permettono di operare senza il bisogno di scendere a **basso livello**, sebbene sia chiaro librerie native e non di Php sono tutte librerie che si basano su un linguaggio ad **alto livello**

> in informatica **basso livello** è tutto quel codice che si avvicina al linguaggio macchina, mentre **alto livello** è tutto quel linguaggio che si avvicina al nostro linguaggio umano, quindi più comprensibile. La questione è che alcune librerie nascendo in altri settori (non web) vengono semplicemente bind*ate* ossia tradotte, ma per un utilizzo veloce ed immediato abbiamo bisogno di Package o Librerie esterne che siano più ad alto livello, ma è solo una questione di facilità.

Quando avviamo un Progetto od un sito alle volte necessitiamo di avere un modo semplice per realizzare la nostra idea, quindi perché re-inventare la ruota del carro quando esistono infiniti progetti open-source alcuni anche molto ben fatti, eleganti e puliti?

**Composer** penserà al caricamento di tutte le librerie di cui necessitiamo salvando le tali librerie dentro la cartella /vendor del nostro progetto.

```COMPOSER
composer install *libreria_da_installare_o_progetto*
```

A progetto già avviato se necessitiamo di avere un nuovo Package/Libreria basterà:

```COMPOSER
composer require *libreria_da_installare_o_progetto* *3.0.4*
```

Come vedete è possibile specificare anche la versione della libreria di nostro interesse.

[Packagist](http://packagist.org) per cercare tra i progetti presenti in Composer, altrimenti per vedere tutti i [Trends](http://phptrends.com/top).

> in automatico Composer cercherà di installare la versione più recente e stabile del software via **GitHub** o altri Versioning, in situazioni aziendali vorremo aver la necessità di un software di Versioning non pubblico, in quel caso è possibile descrivere la fonte nel nostro progetto.