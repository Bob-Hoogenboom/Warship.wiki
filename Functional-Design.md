# Functional design

---

## Introduction
The game Warship is beining develop on behalf of the Koninklijke Marine (Royal Dutch Navy).
Warship is a turn-based strategy game where the player gets multiple missions to complete.
This game will be played on a hexagon grid map where the player controls a team of ships.
Within this game are multiple kinds of boats that can be identified.

---

## Target audience
The target audience will be future marines and marines who are being trained.
The game also will be used to reach potential future naval personnel who can be reached through this game at various events.
The game must be usable for this and must stand out.
It is important that the game is easy to play without extensive explanations and contains short play sessions of a maximum of 5 minutes.
The game must run standalone on a PC and also be easy to follow on a large screen to attract spectators.

---

## Stakeholders
Client:
- Koninklijke Marine

Questable
- Product owner:
- - Bob HoogenBoom (Lead Developer)
- - Lucas de Kuyper (Lead Artist)
- Team
- - Artist
- - - Noa Doorenspleet (Scrum master)
- - - Faye den Hartog
- - - Wim Op 't Land
- - - Lucas de Kuyper
- - Developer
- - - Diego Ramón Schluter (Note taker)
- - - Robin Knol
- - - Bob Hoogenboom

---

## Description of functions

### Core Gameplay
The core gameplay of Warship will be made of missions.
There will be multiple missions that the player can either choose or complete.

- Battle: In the battle mission you have to defeat a fleet of enemy marine ships. In order to defeat these ships the player has to think of a strategy in order to achieve the objective. The players team will consist of 3 or more ships, this makes it possible for the player to think strategically about the next move to make.
- Rescue: Within this mission, the player has to rescue civilians and bring them back to base. Along the way you will meet enemy warships but it’s up to the player to either battle or avoid them and flee. Battling will of course put the civilians in danger, but you can also gain resources this way.
- Escort: The escort mission makes the player escort some heavy shipments across the sea. This shipment is valuable and is wanted by enemy ships. It’s the player’s job to protect this shipment at all costs and deliver it to the other allies.

The player will move ships over a grid-like map.
This map uses hexagons as spots where the player ships can move to.
The player ships can attack and defeat enemy ships to win.

### Game Mechanics

### Game Flow
Players will select a mission to complete.
The missions consist of the following games:
- Eliminate enemies
- Escort Cargo ships

### Vehicles
???
???

### Interface
Through the interface the player can interact with the game.

![Flowchart of main menu](https://cdn.discordapp.com/attachments/827218532826611722/1100685916143628299/MainMenu.drawio_1.png)
![Flow chart of options](https://cdn.discordapp.com/attachments/827218532826611722/1100685915841630208/OptionsMenu.drawio.png)

---

## Functional Requirements

### Start Screen
This will be the very first screen the player will see, from here they can navigate throughout the screen.

#### Gamemodes
This will be where the player can select which level they want to do.
- Level 1
- Level 2

#### Options
In this window the player will be able to optimize their game to run and play well.
- Video
- Audio

#### Exit
This button will allow the player to close the application.

### In-Game
#### Pause
This menu will show up when you press the pause button in game. This will stop the time in-game and give you the possibility to continue, restart, change options or quit the game.
- Continue
- Restart
- Options
- - Video
- - Volume
- Exit to home screen

#### Functional UI
This will be the players 
- Health points 
- Timer