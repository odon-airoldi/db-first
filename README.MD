# TRACCIA
Modellizzare la struttura di una tabella per memorizzare tutti i dati riguardanti delle auto usate messe in vendita da un concessionario.

Nome tabella: Auto usate

NOME COLONNA                TIPO DI DATO                ATTRIBUTI

- id                        MEDIUMINT                   PRIMARY KEY AUTO_INCREMENT
- marca                     VARCHAR(16)                 INDEX NOT NULL
- modello                   VARCHAR(16)                 INDEX NOT NULL
- colore                    VARCHAR(8)                  NULL
- data immatricolazione     YEAR                        INDEX NOT NULL
- chilometraggio            MEDIUMINT                   INDEX NOT NULL
- proprietari               TINYINT                     NULL DEFAULT(1)
- carburante                VARCHAR(16)                 NULL
- tipo di cambio            VARCHAR(8)                  NULL
- potenza Kw                SMALLINT                    NULL
- descrizione               TEXT                        NULL
- immagine                  VARCHAR(32)                 NULL DEFAULT(/img/placeholder.png)
- prezzo                    MEDIUMINT                   NULL