# Salads Cards

A trading card marketplace website styled after TCGplayer, built for Visual Programming I (E-Commerce Platform project).
Products and payments are simulated.

## Features
- Product catalog with images, prices, search and filters (type, rarity, set, max price, sort)
- Product page with description, card condition (changes the price) and Add to cart
- Shopping cart: change quantities, remove items, total price
- Checkout with address and payment method form (simulated)
- Custom login and registration (demo accounts, saved in the browser)
- My collection: profile with picture, about me and social links, add your own cards with images, set prices and list cards for sale
- Order history with card photos
- Admin panel: add, edit and delete listings, change price and stock, see all orders with shipping addresses
- Mascots, sage green theme, light and dark mode, responsive layout

## Run it
Open `index.html` in a browser, or use the Live Server extension in VS Code. No install or build step.

## Demo accounts
- Admin: `admin` / `admin123`
- Anyone can register a new account on the login screen.

## Notes
All data (accounts, cards, orders) is saved in the browser's localStorage on one device and is not shared between people.
Passwords are hashed in the browser, but this is a demo and not real security.

## Tech
HTML, CSS and plain JavaScript in a single file. No framework.
