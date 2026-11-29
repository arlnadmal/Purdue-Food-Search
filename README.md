# Purdue-Food-Search
A program that checks the current menu for every dining hall at Purdue
and shows where each of your favorite foods is being served, along with
the nutrition facts for each of these foods.

## The Problem
Clicking through the Purdue Menus app and scrolling through each dining hall's menus just to find
one food that you like is time consuming and frustrating, especially for picky eaters. You have to click
on the menu for each dining hall and scroll through every meal served, carefully observing the names to find
one that you like.

## How It Works
This program uses the Purdue Housing & Dining API to check the daily menu for each of the dining halls at Purdue. It uses a file containing all the users favorite foods in tandem with this in order to display all, if any, the favorite foods of the user that are on the daily menu.
This program also checks if the name of a meal served contains any disliked foods listed. It then displays
a page that contains all your favorite foods currently being served along with the dining hall serving each of them.
It gets the nutrition information for each meal from the API and links each meal to a page that displays this information.

| Class | Role                                                                          |
|---|-------------------------------------------------------------------------------|
| Main | Runs the whole program and opens the HTML page in the browser.                |
| DiningAPIClient | Communicates with the API and parses the response.                            |
| PageGenerator | Generates the HTML pages.                                                     |
| Matcher | Provides a comparison method to determine if an item is a match for the user. |
| Tags | Provides methods to aid in creating HTML pages.                               |

## Tech Stack
 - Language: Java
 - Build Tool: Maven
 - Communicating with API: HttpClient (built-in library)
 - Opening HTML files in browser: Desktop (built-in library)
 - Parsing JSON response: Jackson
 - Storing favorites and dislikes: .txt files
 - API: Purdue Housing and Food Services API
 - Easy running from terminal: make
 - Output: HTML

## Setup:
### Requirements:
 - Java JDK 25 or newer
 - Maven
 - make
 - Browser

### Steps:
1. Clone repository
2. cd into repository
3. Add favorites to favorites.txt line by line
   - Sample favorites are already present in the file
4. Add dislikes to dislikes.txt line by line
   - Sample dislikes are already present in the file
5. Run program with make run
   - Will open page in your default browser
6. Click on any menu item to view its nutrition facts
7. Scroll to the bottom of the page and click on the favorites and dislikes buttons to view either one

## Roadmap:
 - [x] Setup GitHub repository and Maven
 - [x] Communicate with API using HttpClient library
 - [x] Parse JSON response with Jackson library
 - [x] Add favorites
 - [x] Compare menu items to favorites
 - [x] Add dislikes
 - [x] Compare menu items to both favorites and dislikes
 - [x] Repeat steps for all Dining Halls
 - [x] Generate HTML page displaying results instead of printing to console
 - [x] Automatically open HTML page in browser
 - [x] Add favorites and dislikes HTML pages so they can be viewed in browser
 - [x] Add buttons to allow access to these HTML pages
 - [x] Generate HTML page for nutrition facts for each menu item
 - [x] Hyperlink all menu items to HTML pages displaying their respective nutrition facts
 - [x] Add Makefile
 - [ ] Add ability to manipulate favorites and dislikes from HTML page
 - [ ] Improve the aesthetics of the pages

## Demo
Demo Video Link: https://drive.google.com/file/d/1Iw59PIbwWJcjqMNKmc96cAdO4hR9xbEV/view?usp=sharing