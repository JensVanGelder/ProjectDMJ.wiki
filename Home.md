# Probleemstelling Project Damp:

### Basis:

A program that is able to read and edit a file with game titles. A user needs to be able to view the whole list of games and should be able to delete/add games to this list.

### Extra:

An application where a user is able to create an account which will contain a library of all the games the user owns. The user needs to be able to create an account or log into an existing account. Once they are logged in they need to be able to view their profile which includes their user info and library of games. The user needs to be able to update their Library with new games and to update their personal account info.

Game Library
Profile/account (extra)
Wishlist (extra)
Friends list(extra)
Game ratings(extra)

## Omschrijving:


###  1. (MVP) Game needs
* int ID
* string name
* datetime release date
* string genre
* string developer


Extras:


* decimal price
* double rating


### 2. (Extras) User needs
* int ID
* string username
* string email
* string country
* string real name
* int age
* list<Game> library
* list wishlist

### 3. (Extras) Library needs
* int User ID
* list<Games> userLibrary


## Verloop:

1. ### MVP
* Game toevoegen
* Game verwijderen
* Game library weergeven
### 2. Extra
* Account aanmaken/login
* Account verwijderen
* Profiel weergeven
* Profiel wijzigen
* Game info bekijken
* shop bekijken
* wishlist maken
* profielfoto toevoegen
* friendship request
* “fake” admin account met extra menu
* “email” naar friend

## (MVP) Flowchart
![](https://lh5.googleusercontent.com/NEQUd0XIseXTM7BUM9OxoJV1Sm3nvbjPYWaJTb8xhHYFndAUW9jW-PGrrl5WTSDt7LNT02B780kcpBQkSF9MDgcCpb1qUcZpby4Y_UwjKe0hYGqVH-qEyFDb73BCogxRGvRrwX55)

## (Extra) Flowchart
![](https://lh4.googleusercontent.com/H0563G7F85a1le43VEDTBTQQ7yLvPaO6eu9H98I-6VvTIhhE8Z5yBGqprSfC1Wp8Wd73wkuElPTKc-gm8ACrK_T5NjG7IgFamdYoTN44)