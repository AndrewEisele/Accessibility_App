# Accessibility_App
The accessibility app sorts and prints the top 10 accessible games (based on age requirements, languages, price, and platform) for all games in the steam.csv file for each genre, allowing the user to input which genre they'd like to sort through.
> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Accessibility App helps Steam game customers select which game to buy off of the Steam Market. However, when searching for games, it can be hard to find a game that matches the requirements you meet. With the Accessibility App, users are able to easily parse through all games in the steam.csv file and sort through them by genre, while sorting them by accessibility score, which is calculated using age requirements, languages available, price, and platforms available. Users are also able to entire in the parameters in which they fulfill, so they can find the games that fit them best.

## What it does
My app answers three questions:
1. **Average Accessibility Score:** Which genre has the highest average accessibility score?
  - My program solves this question by grouping the genre scores together, averaging them, and sorting them from highest to lowest. Finally, it prints out the list and rounds it to two decimal places.
2. **Most Accessible Game:** What is the single most accessible game in a given category?
  - My program solves this question by first setting genre equal to a given genre (genre = "Racing"). Then, using in_genre, it sorts the list of games into lists of games by genre. Then, it sorts each new genre list by accessibility score and puts it in descending order. Finally, using ranked.iloc[0], it finds the most accessible game. 
3. **All Platform Games:** What share of games in a given genre run on all three platforms?
  - My program solves this question by first adding a new column which is only true if the game is available on all three platforms. Then, it sorts the groups into rows per genre, and finally it finds the percentage using the .mean method and multiplying the value by 100 and sorts it in descending order.


## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- CheapShark Web API Tool

## How to run it
First, you must add the steam_games.csv data file into the Google Colab. Then, run the setup cells and connect the notebook to your Drive.
Then run the _main()_ cell (or run all) and then follow the steps asked by the program. You should see either a table with 10 games and their data, or a list of games that fits your criteria.

## Example output
Loaded 1000 games.

What would you like to do?
 
  1 - See the top 10 most accessible games in a genre
  
  2 - Find games that fit me (my age, platform, budget, languages)
  
  q - Quit

Your choice: 1

Genres: Action, Adventure, Casual, Early Access, Free To Play, Indie, Massively Multiplayer, RPG, Racing, Simulation, Sports, Strategy

Enter a genre: Casual

Checking 10 games on CheapShark...

Top 10 most accessible 'Casual' games (out of 146)

Game                                   Score    Price   Lowest  Bonus
--------------------------------------------------------------------------
 1  Dota Underlords                         10.0     Free        -       
 2  Garry's Mod                              9.8    $5.99    $2.49       
 3  World of Guns: Gun Disassembly           9.6     Free        -       
 4  Game Dev Tycoon                          9.5    $3.49    $1.99       
 5  SpeedRunners                             9.3   $14.99    $1.00       
 6  Plague Inc: Evolved                      9.2    $4.49    $1.49       
 7  Farm Together                            9.2   $19.99    $4.80       
 8  Business Tour - Board Game with Online   9.2     Free        -       
 9  Clicker Heroes                           9.2     Free        -       
10  Aperture Desk Job                        9.2     Free        -       

## AI Use Disclosure
I used AI tools while completing this work: Yes

If yes:
Tools used (include all): Claude AI, ChatGPT

What I asked AI for (1-2 lines): I asked AI how to use some functions I didn't know to complete some functions so they could work correctly. I also asked AI to help me debug problems in my code.

What I added, changed, or fixed in the AI's output (1-2 lines): In the AI's output, I changed some of it to make more sense with what I wanted my program to output and fixed some of the mistakes that it made.

What I designed and wrote entirely myself (1-2 lines): I designed every function and class, but didn't design all of the setup cells. In terms of writing the code, I wrote the code for the most part, only with some help from AI in taking the code to the next level and helping debug the code I wrote.

I understand every line of code I am submitting: Yes

## Author
Andrew Eisele
