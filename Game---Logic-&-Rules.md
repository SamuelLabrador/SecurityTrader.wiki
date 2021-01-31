## Table of Contents ##
* [Initialization](#initialization)
* [Game Play](#game-play)
  * [Phase 1](#phase-1)
  * [Phase 2](#phase-2)
  * [Phase 3](#phase-3)
  * [Additional Computations](#additional-computations)
  * [Buy & Sell Securities](#buy--sell-securities)
  * [Choose a lobbyist](#choose-a-lobbyist)
* [End Game](#end-game)
* [Game Logic Graph](#game-logic-graph)

## Initialization ##
- Players are randomly given a predefined amount of securities ($TSLA, $AMC, and $GME) and cash.
  - Although not defined in this guide, starting configurations should seem somewhat random.
- The market price for each security all starts the same $50

## Game Play ##
There are 5 total rounds in Security Trader. Each round consists of 3 phases of input. After the 3 phases, some additional rng and computation is required.

### Phase 1 ###
1. Each player is given a prompt to choose one security ($TSLA, $AMC, or $GME) they want to buy or sell later. (3 possible inputs from each player)
1. Once a security is chosen, they must wait for other players to choose a security (if any)
1. Once all players have chosen a security, their choices are revealed to everyone. 

### Phase 2 ###
1. Players decide how many securities (security chosen in phase 1) to sell or buy. (18 possible inputs from each player.)
    * Note: If a player doesn't have any securities (ie 0 shares of $AMC), they cannot sell it.
1. Once they choose to how many securities to buy or sell, they must wait for other player to do the same (if any)
1. Once all players have chosen how many securities to buy or sell, their option to BUY or SELL is revealed to everyone.
    * Note: The amount of securities that they're buying or selling are NOT revealed yet.

### Phase 3 ###
1. Players decide if they want to increase or decrease the price of a particular security. (6 possible inputs from each player)
    * If a player is the lobbyist, they can perform this action one more time (In other words, casting 2 votes).
    * This lobbyist effect only occurs on turns 2-4
1. Once they choose to increase or decrease the price of a security, they must wait for other players to do the same.
1. Once all players have chosen to increase or decrease the price of a security, their choice is revealed to everyone. 

### Additional Computations ###
  * The game has a wild card factor that could randomly affect the price of a security. This effect is only applied on turns 1-4. 
  * Calculation of a securities price based on input from Phase 3 and the wild card factor.

### Buy & Sell Securities ###
  * Each players choice from Phases 1 and 2 are now in effect. 
  * Each player MUST sell or buy a certain amount (Phase 2 Input) of securities(Phase 1 Input).
    * If a player cannot afford to buy a certain amount of securities, they MUST sell off some of their securities at half price to afford it.
    * If a player cannot afford to buy a certain amount of securities after they sell off their securities, they are eliminated from the game. 

### Choose a lobbyist ### 
* The player with the most money becomes the lobbyist. They get to cast an extra decision in Phase 3.

## End Game ##
1. On round 5, phases 1 and 2 are ignored. All players must sell their entire inventory of securities. 
1. Players are immediately thrown into phase 3. No lobbyist effects may occur. 
1. Once all players complete phase 3, the market changes are calculated and the players MUST sell all of their securities at that price. 

## Game Logic Graph ##
![game_logic (1)](https://user-images.githubusercontent.com/32395888/106372108-4190a080-6321-11eb-8af8-d674697c2a41.png)

