# Google_Christmas_Gift_Sheets_Script
A script used to automate certain features of a collection of google sheets used for christmas gift exchanges

# How it works
This system has been developed for my own personal use case. I was tired of creating group chats of every combination of people within a gift exchange to make sure gifts weren't being repeated. The system uses a colleciton of google sheets that are either a gift sheet or a wishlist. Each person within the gift exchange has a wishlist and a gift sheet. People can only view their own wishlist and can view every gift sheet other than their own. View persmissions are enforced using the google drive folder/sharing system.

A wishlist is used to enter anything you may want for a christmas gift exchange. The system supports ranking items and sorting based on ranks. Upon each edit the wishlist script will send the data to the person's respective gift sheet.

Gift sheets are used by everyone else to coordinate who is getting what gift for that person. Items can be marked as claimed by a gifter, notes can be left by gifters on an item such as "hey I think this gift would be extra good if so and so got it", and idea gifts can be created by gifters. The script for the gift sheet implements a feature where when the ideas section is full, an empty row is automatically created (this also helps with ensuring the data from the wishlist is sent to the correct cells in the gift sheet).

# Google sheet templates used
Wishlist: https://docs.google.com/spreadsheets/d/1EUgGJdA0FHUeygNaIKq4J0o5FF1U8ga27bcurw4hPRY/edit?usp=sharing

Gift Sheet: https://docs.google.com/spreadsheets/d/1NJ7FlinqFpZpF8qy5b0RP4aGI6GL5rmEVIsC66fObFA/edit?usp=sharing