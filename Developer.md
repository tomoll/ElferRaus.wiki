the following listing represents a strict MVC-Architecture

#### Main - elferraus ####

Contains the main-class which initializes the whole game and the Module-class where you can choose the Modules 

#### Controller -elferraus.controller ####

Contains the Interface for the methods which control the whole gamehandling and the exchange betwenn the model and view Layer with the Observer

#### Entities  -elferraus.entities ####

Contains different classes which are necessary for the game like the IMainStack, IPlayer, IMainArray, ICard, IPlayerDeck. Furtherone there is also the Interface for the different GameState which is programmed as a Statemachine and named IStates. Its the implemantation of the State-Pattern.

#### View -elferraus.tui ####

* **Tui**
    * the class for the text user interface, its addedd to the Observer as an Observable 

#### View -elferraus.gui ####

* **Gui**
    * the class for the graphical user interface, it consists of the main Frame GuiTest and the 3 Panels 
    * DeckPanel, MainArraPanel and MainStackPanel. Similiar to the Tui its addes to the Observer.

#### Observer -elferraus.util.Observer ####

Contains the IObserver and the IObservable Interfaces with the methods to add/remove or notify those.
