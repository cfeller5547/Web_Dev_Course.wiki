## Home
Welcome to the GitHub wiki for my web development project, an e-commerce website designed to showcase and sell tech products. This project was created as part of my coursework at CSU East Bay and is hosted at https://csweb01.csueastbay.edu/~ba2442/index.html.

### Project Overview
The website involves Bootstrap, specifically utilizing a template from [ThemeWagon](https://themewagon.com/themes/ministore/) called MiniStore. This choice allowed me to fast-track the development process and create a responsive design that works for all screen sizes ensuring that the site is mobile-friendly.

### Navigation Bar
One enhancement that I added is the modularization of the navigation bar. By taking the navbar code from index.html and placing it into a separate JavaScript file (navbar.js), I am able to reuse the navbar across multiple pages. The navbar is dynamically inserted into each page using document.getElementById("navbar-container").innerHTML.

The user interaction with the login and logout functionality is set up through a custom dropdown menu. This menu is toggled by a user icon and controlled by an inline script function named toggleDropdown.

### Shop Page and Item Previews
The shop page is the center of the e-commerce site, dynamically displaying a collection of products. This functionality is achieved through the use of a JavaScript module (data.js) that exports an array of shop item objects, each representing a product with properties such as id, img, title, price, and description.

The shop items are rendered on shop.html using Bootstrap's card components, offering a visually clean layout. Each item includes an image, title, price, and an "Add to Cart" button, with a modal setup for item previews. When a user clicks on an item's image, a detailed description of the product is displayed in a modal (itemPreviewModal), allowing for a preview look without leaving the page.

### Technical Implementation
The dynamic rendering of shop items and the modal preview functionality is enabled by custom JavaScript code embedded within shop.html. This script imports the ShopItems array from data.js and iterates over it to generate HTML content for each item, which is then added to the shop's container. Event listeners are attached to the images of each product to trigger the modal display.