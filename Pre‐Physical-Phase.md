# Core Design
* Each player starts with 5 coins
* On their turn, a player can choose to toss a coin into the well to draw a card or to pass their turn and save a coin
* Once a player runs out of coins, and doesn't gain more during their turn, they are removed from the game
* Last player with coins remaining wins the game
## Design Defense

* Using the coins as both a measurement of health and as a currency, players are tasked with balancing their ambitions as well as weighing risk vs reward
* Despite players being able to pass their turn, effectively prolonging the game, this does not save them from being eliminated
  * Although player agency is important, players are not meant to feel in control of the Well Of Fate
  * This discouragement of passivity is meant to embolden players to take risks when they otherwise might not


# Card Archetypes
**Three types of cards will be present from the Well**

### Standard
These cards activate when drawn by the player, they're the most abundant and the most simple

### Event
These cards have effects that effect ALL players and have a condition that must be met before they activate; once drawn they remain on the table until the condition has been met

### Held
These cards stay with a player and can be used on their turn instead of spending a coin or passing their turn


## First Draft Card Effects
![image](https://github.com/user-attachments/assets/f933b6f8-ca32-45b4-aa89-7ff0d1b0a9e1)

# Machinations Mock-Up
* This is a simulation for a single player with a 2nd player for the sake of a resource pool to pull from
* Although the Event and Held cards cannot be directly simulated within Machinations, this simulation still allows for the frequency of Held and Event cards to be tested against the standard cards
![image](https://github.com/user-attachments/assets/dde4c204-265b-4c32-b3db-92b60bf44db4)

