# 02. Lezione
## Programmazione Procedurale in PHP

*La lezione all'Upter è sicuramente più esaustiva e __vedere & fare__ di certo permette di seguire meglio queste dispense.*

> Una volta aver installato tutto quello che serve per lavorare iniziamo a Lavorare!!!

### Richiesta HTTP

Una Richiesta HTTP è una richiesta (**Request**) inviata da un *Client* ad un *Server*, sfrutta vari protocolli tra cui quello TCP/IP e viene instradata. Il *Server*, avendo **Apache** installato, riceve la richiesta e la elabora inviando una risposta (**Response**).
In un sito statico (dove per statico non si intendono le *animazioni*, ma è inerente a come viene elaborata la *Response* se staticamente o dinamicamente). Da qui possiamo già sezionare la *Response* che da il server:

  * **Statica** - *http://localhost/specific_file.txt* | *http://localhost/index.html* | *http://localhost/img/file.jpg*
  * **Dinamica** - *http://localhost/it/2014/titolo-articolo* | *http://localhost/about-us* | *http://localhost/img/id_file/crop_size/file.jpg*
  
