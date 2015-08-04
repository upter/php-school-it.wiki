# 01. Lezione
## Installare l'ambiente di lavoro

*La lezione all'Upter è sicuramente più esaustiva e __vedere & fare__ di certo permette di seguire meglio queste dispense.*

Per iniziare a lavorare subito su progetti Php seguendo quelle che sono le Best Practices ad oggi in vigore è possibile seguire molteplici strade:

  * Installare una VM (Virtual Machine), dove girerà una completa versione di Linux Server come ad esempio Ubuntu Server 14.04 LTS.
  * Installare sul proprio pc un programmino generico come WAMP, XAMP o LAMP server.
  

> **Consigli**: *Il primo metodo è consigliato in ambito lavorativo, poiché una Virtual Machine emula un vero Server in Produzione. Il setup è più complesso, ma qual ora volessimo installare una libreria o fare un upgrade della versione di Php non perdiamo nulla. Il secondo metodo invece ci ritroviamo ad avere poche possibilità di estendere l'ambiente di lavoro con il contro che se sbagliamo qualcosa rischiamo di perdere tutto.*

### Installare la VM e Ubuntu Server 14.04 LTS

Per installare una Virtual Machine andremo ad utilizzare Virtual Box. VB è un programma di emulazione dei sistemi operativi, quindi dovremmo installare una versione di Linux a noi utile (Linux Ubuntu Server 14.04 LTS può andar bene). 

> **Attenzione**: basta installare una Sola VM con un solo Sistema operativo per tutti i nostri progetti.

Per installare VirtualBox [Cliccare qui](https://www.virtualbox.org), sia chiaro se il nostro pc monta già un sistema operativo Linux non occorre installare alcuna VM. E' anche chiaro che necessiteremo di avere i file .iso del nostro sistema operativo [Ubuntu Server 14.04 LTS](http://www.ubuntu.com/download/server)

### Iniziamo ad installare LAMP

LAMP sta per Linux Apache MySQL e PHP, piccola curiosità PHP il logo è un elefante proprio perché il lettering del **PHP** sembra il profilo di un elefante...

#### Installiamo Apache
```
sudo apt-get update
sudo apt-get install apache2
```

#### Installiamo MySQL
```
sudo apt-get install mysql-server php5-mysql
```
>Come abbiamo visto a lezione MySQL, necessità di pochi altri passaggi per essere messo in sicurezza nella versione del Server di Produzione.

#### Installiamo PHP e alcune Librerie di uso comune
```
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-gd php5-common php5-curl
```
>Per capire le librerie che abbiamo installato: cUrl (serve per leggere via script pagine HTML e fare richieste Http), mentre GD serve per elaborare le immagini via script, quindi ridimensionare immagini uploadate.

#### Installiamo PhpMyAdmin
In primo luogo PhpMyAdmin è un'interfaccia web che permette di interfacciarsi a MySQL (MySQL funziona da Riga di Comando). Seguire le istruzioni ed impostare:

  * Username e Password di MySQL
  * Server Apache

```
sudo apt-get update
sudo apt-get install phpmyadmin
```

A chiusura installazione è raccomandabile installare e ricaricare Apache:
```
sudo php5enmod mcrypt
sudo service apache2 restart
```

**Alla prossima Lezione!**