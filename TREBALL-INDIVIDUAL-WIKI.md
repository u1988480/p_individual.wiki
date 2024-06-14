# i. Introducció
Aquest informe descriu el procés de desenvolupament d'un joc de memòria utilitzant Phaser.io. El projecte inclou la implementació de dos modes de joc, un sistema de puntuació i rànquing, una interfície estilitzada amb CSS i JavaScript, així com un sistema de guardar i carregar partida. L'objectiu principal és crear una experiència de joc atractiva i funcional que permeti als jugadors seleccionar entre diferents modes de joc i mantenir el progrés.

# ii. Descripció del Disseny del Joc
El joc de memòria està dissenyat amb dues modalitats de joc diferenciades:

1. Mode 1: Aquest mode permet als jugadors seleccionar el nombre de cartes i la dificultat abans de començar el joc. Un cop seleccionades les opcions, es juga un nivell fix.
   
2. Mode 2: En aquest mode, la dificultat augmenta progressivament cada cop que el jugador completa un nivell. Els increments de dificultat es basen en:
   - Augmentar el nombre de cartes fins a un màxim establert.
   - Reduir el temps disponible per memoritzar les cartes.
   - Augmentar les penalitzacions per errors.

El joc també compta amb un menú principal amb les següents opcions:
- Jugar: Permet triar entre els dos modes de joc.
- Puntuacions: Mostra un rànquing amb les millors puntuacions obtingudes.
- Opcions: Inclou la configuració del joc, com el nombre de cartes, la dificultat i la selecció del nivell inicial per al Mode 2.
- Carregar: Permet carregar partides guardades anteriorment.

# iii. Descripció de les Parts Més Rellevants de la Implementació

1. Modes de Joc
   - Mode 1: La configuració inicial del joc es basa en les opcions seleccionades per l'usuari, com el nombre de cartes i la dificultat.
   - Mode 2: Aquest mode està dissenyat per augmentar la dificultat de manera contínua després de cada nivell completat. Les variables de joc com el nombre de cartes, el temps disponible i la penalització per errors es modifiquen progressivament.
### Informe de Desenvolupament del Joc de Memòria

#### i. Introducció
Aquest informe descriu el procés de desenvolupament d'un joc de memòria utilitzant Phaser.io. El projecte inclou la implementació de dos modes de joc, un sistema de puntuació i rànquing, una interfície estilitzada amb CSS i JavaScript, així com un sistema de guardar i carregar partida. L'objectiu principal és crear una experiència de joc atractiva i funcional que permeti als jugadors seleccionar entre diferents modes de joc i mantenir el progrés.

#### ii. Descripció del Disseny del Joc
El joc de memòria està dissenyat amb dues modalitats de joc diferenciades:

1. **Mode 1**: Aquest mode permet als jugadors seleccionar el nombre de cartes i la dificultat abans de començar el joc. Un cop seleccionades les opcions, es juga un nivell fix.
   
2. **Mode 2**: En aquest mode, la dificultat augmenta progressivament cada cop que el jugador completa un nivell. Els increments de dificultat es basen en:
   - Augmentar el nombre de cartes fins a un màxim establert.
   - Reduir el temps disponible per memoritzar les cartes.
   - Augmentar les penalitzacions per errors.

El joc també compta amb un menú principal amb les següents opcions:
- **Jugar**: Permet triar entre els dos modes de joc.
- **Puntuacions**: Mostra un rànquing amb les millors puntuacions obtingudes.
- **Opcions**: Inclou la configuració del joc, com el nombre de cartes, la dificultat i la selecció del nivell inicial per al Mode 2.
- **Carregar**: Permet carregar partides guardades anteriorment.

#### iii. Descripció de les Parts Més Rellevants de la Implementació

1. **Modes de Joc**
   - **Mode 1**: La configuració inicial del joc es basa en les opcions seleccionades per l'usuari, com el nombre de cartes i la dificultat.
   - **Mode 2**: Aquest mode està dissenyat per augmentar la dificultat de manera contínua després de cada nivell completat. Les variables de joc com el nombre de cartes, el temps disponible i la penalització per errors es modifiquen progressivament.

2. **Sistema de Puntuació i Rànquing**
   - En el Mode 2, es manté un rànquing de punts per motivar els jugadors a millorar les seves puntuacions. La puntuació inicial es decrementarà en funció dels errors comesos i es mostrarà un missatge de victòria o derrota basat en els punts restants.
   - El rànquing es guarda al `localStorage` del navegador i es pot consultar des del menú principal.

3. **Sistema de Guardar i Carregar Partida**
   - El sistema permet als jugadors guardar l'estat de la partida en qualsevol moment i carregar-la més tard per continuar jugant. Aquest sistema guarda informació com l'estat actual de les cartes, la puntuació i el nivell.
   - Les dades es guarden en el `localStorage` del navegador, assegurant així la persistència de les partides entre sessions.

4. **Estilització i Coherència Visual**
   - S'ha utilitzat CSS i JavaScript per crear una interfície d'usuari atractiva i coherent. Tots els elements del joc, incloent els menús i les cartes, tenen un estil uniforme que millora l'experiència visual del jugador.
   - L'alineació i estil del text, com el de la puntuació, s'han ajustat per garantir que es presentin de manera clara i centrada a la pantalla.

#### iv. Conclusions i Problemes Trobats

El desenvolupament del joc de memòria amb Phaser.io ha permès crear una experiència de joc robusta i personalitzable. Els modes de joc proporcionen diferents nivells de dificultat i desafiaments progressius, mantenint l'interès dels jugadors. El sistema de puntuació i rànquing afegeix un element competitiu que motiva els jugadors a millorar.

**Problemes Trobats:**
- **Gestió de l'Alineació del Text**: Va ser un repte assegurar que el text es mostrés correctament centrat a la pantalla, especialment quan es redimensionava la finestra del navegador.
- **Persistència de Dades**: Garantir que les dades es guardessin i carreguessin correctament des del `localStorage` va requerir una atenció especial per evitar pèrdues de dades.
- **Ajust de Dificultat**: Trobar un equilibri adequat en l'increment de la dificultat en el Mode 2 va ser crucial per mantenir el joc desafiante però no frustrant per als jugadors.

En conclusió, el projecte ha estat un èxit en la creació d'un joc de memòria entretingut i visualment atractiu, amb funcionalitats que permeten als jugadors gaudir de diferents modes de joc i mantenir el seu progrés.