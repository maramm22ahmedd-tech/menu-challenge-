# Menu page task

Work in `menu.html`. Open the page in a browser and keep the developer console open (F12, then the Console tab). Write your JavaScript in the `<script>` at the bottom of the page, after `const menu_items`.

## 1. Look at the starter card

The `<div>` with id `menu_list` already contains one `<div>` with class `card`. That card is the dish **Koshary large**: image, title, description, category, kitchen, and price.

This card is the pattern for every dish on the menu.

## 2. Repeat the card and watch the page

Copy that whole `card` div and paste it several times inside `#menu_list`, so the list holds more than one card. Save the file and reload the page.

Look at the menu and answer these questions:

- How many cards do you see?
- Are they different dishes, or the same dish repeated?
- What would you have to edit by hand to make each card a different dish?

## 3. Remove the copies and reload

Delete the extra cards so `#menu_list` contains only the original card again. Save and reload. The menu should show a single dish.

## 4. Build the menu from `menu_items`

`menu_items` is an array of dish objects. Each object has the details of one dish: `image`, `imageAlt`, `title`, `description`, `category`, `kitchenName`, `kitchenUrl`, `price`, and `id`.

Loop `menu_items` and generate one card per dish inside `#menu_list`. Use the starter card as the HTML shape, and fill each part from the current object instead of leaving the Koshary text in every card.

Clear `#menu_list` before you add the cards, so the starter card is not left on the page as an extra dish.

Reload and check that every dish from the array appears once, with its own image, title, and price.

## 5. Show the real dish count

The `<p>` with id `menu_status` currently says `1 dish`. Set its text to the actual number of dishes in `menu_items`.

Reload and confirm the paragraph matches the length of the array.

## 6. Build `categories_list` with `map`

Create a new array named `categories_list`. Build it from `menu_items` with the `map` method, taking the `category` of each dish.

## 7. Check the array in the console

Log `categories_list` with `console.log` and reload. Read the console and note:

- Which categories appear?
- Does any category appear more than once? Why?

## 8. Draw the category filter

The `<div>` with id `menu_categories` contains one `<span>` (the chip that says **All**). Loop `categories_list` and, for each category, append a copy of that span into `#menu_categories`. Set the text of each copy to the category name so the row shows the categories from the array. Leave the original **All** span in place.

Reload and look at the Category row under the filters.

## Done when

- `#menu_list` shows one card for every object in `menu_items`.
- `#menu_status` shows how many dishes are in that array.
- The console prints `categories_list`.
- `#menu_categories` shows the **All** chip plus one chip for each value in `categories_list`.
