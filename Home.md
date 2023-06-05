__Welcome to the Project2-AP-IE- Github wiki!__


_Written by ASN (401104179)_

(برای راحتی کار, به زبان انگلیسی نوشتم)

# ShopAndSellNow ©  - International Online Shop 
## Introduction

This project was divided into multiple parts, with the main parts being the Flask code (written in Python) and the templates of each page written in HTML and styled with CSS. Along with the API that was included in our Flask, the pictures which were uploaded to a site and our csv files that act as our databases.
We will analyze each part one by one.

***

### #Flask.py
This file is a Flask web application for an online marketplace where users can view, add, and remove items from different categories such as clothing, electronics, kitchenware, and miscellaneous. The application consists of a main page displaying items, a sell page for adding new items, and a cart page for managing the user's shopping cart. The items are stored in a CSV file named 'storage.csv', and the cart items are stored in a CSV file named 'cart.csv'. In this code, we are able to do these things with the main page, sell page, error page, and cart page.

* The main page displays items from different categories, such as clothing, electronics, kitchenware, and miscellaneous. 
* Each item has an image, name, description, and price in IRR and USD.
* Users can add items to their cart by clicking the 'Add to Cart' button on the main page. 
* Users can remove items from their cart by clicking the 'Remove from Cart' button on the cart page. 
* Users can add new items to our online shop's main page by filling out a form on the sell page, accessible from the 'Sell Now!' button. 
* Calculate the total price: The total price of the items in the cart is calculated and displayed in both IRR and USD. 

***


### MainPage.html
This is the HTML document for the front page of my online shop, which includes a CSS style section, a Java script section, and finally the front of the page itself. This is the most important page of any website and I tried to make it as good-looking and easily accessible as possible.

CSS Style Section:

* The CSS styling in the code is used to enhance the appearance of the page and provide a consistent look and feel. I included transitions and hover effects for various elements to provide a more interactive user experience.

Java Script Section:

* The JavaScript in the code is used for handling user interactions, such as scrolling and adding items to the cart. 

HTML Section:

* The header section contains the website logo, a search bar, a shopping cart icon, and a "Sell Now!" button. The navigation section provides links to different item categories. Each category has its own container, displaying item cards with images, names, descriptions, and prices. Users can add items to their cart by clicking the "Add to Cart" button on each item card. They are able to access their shopping cart by pressing the icon in the header. The search button is just for show and only leads to a pre-planned error page.
 
* At the bottom right of the page, there's a "Back to Top" button that appears when the user scrolls down, allowing them to quickly return to the top of the page. The footer contains copyright information and links to other pages. 

* At the very bottom of the page, the footer contains copyright information, as well as links to the home page, about us page, and contact us page. Other than the home page, the other two are for show and only lead to a pre-planned error page.

***

### AddItemPage.html

On this page, one can fill in the details of the item they wish to sell and see it added to the home page when they submit it. As the slogan says, 'Sell Now!'.

The form on the selling page includes the following fields for the seller to fill out: 
* Item Name: A text field limited to 40 characters, where the seller can enter the name of the item. 
* Item Description: A text area limited to 60 characters, where the seller can provide a brief description of the item. 
* Item Price: A text field limited to 12 digits, where the seller can input the price of the item in IRR (Iranian Rial). 
* Item Image: A text field where the seller can provide the URL of the item's image. A link to an image hosting website is also provided for the seller's convenience. 
* Item Category: A dropdown menu with predefined categories such as Clothing, Electronics, Kitchenware, and Miscellaneous, where the seller can select the appropriate category for their item. 
 
***

### ShoppingCartPage.html
On this page, one can see the items they had added to their cart from the home page and see the total price in IRR and USD with live exchange. There's also a button that says 'Pay Now!' which leads to a pre-planned Error Page, as there was no need for a payment page.

Each item in the cart is displayed in a separate block with the following information: 
* Item Image: A thumbnail of the item, displayed at the top right corner of the card. 
* Item Name: The name of the item in bold and larger font size. 
* Item Description: A brief description of the item in a smaller font size and a lighter color. 
* Item Price: The price of each item is displayed in both Iranian Rial (IRR) and US dollars (USD).

***

### storage.csv
This is a csv file made to contain all the items included on the site and displayed on the front page through our Flask code. The column titles are:
* 'image': This cell of each row contains the url of our intended product.
* 'name': This cell of each row contains the name of our intended product.
* 'description': This cell of each row contains the description of our intended product.
* 'category': This cell of each row contains the category to which our intended product belongs.
* 'price_IRR': This cell of each row contains the price of our intended product in Iranian Rials.
* 'price_USD': This cell of each row contains the price of our intended product in US dollars.


### Extras 
Now we get to the fun part. This code includes an API, which connects to a live exchanger site known as [fixer.io](https://apilayer.com/marketplace/exchangerates_data-api) which allows for 100 requests per month, for each email. The images of our shop's website are kept in this [gallery](https://postimg.cc/gallery/VfQJQVy) belonging to the site [postimages.org](https://postimages.org/). This code was made solo, with the help of Bito AI, an extension available on VSCode.
