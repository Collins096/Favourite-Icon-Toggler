# Favorite Icon Toggler

A simple JavaScript project that lets users mark items as favorites by clicking a heart icon. Clicking an empty heart changes it to a filled heart, and clicking it again toggles it back to an empty heart.

## Features

* Display a list of items with favorite buttons.
* Toggle between an empty heart (♡) and a filled heart (❤).
* Dynamically add and remove the `filled` CSS class.
* Update the heart icon based on its current state.
* Clean and reusable JavaScript using event listeners and `forEach()`.

## Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)

## Project Structure

```text
├── index.html
├── styles.css
├── script.js
└── README.md
```

## How It Works

1. Select all favorite icon buttons using `querySelectorAll()`.
2. Loop through the buttons with `forEach()`.
3. Attach a click event listener to each button.
4. When a button is clicked:

   * Check if it has the `filled` class.
   * If it does, remove the class and display an empty heart (♡).
   * If it doesn't, add the class and display a filled heart (❤).

## Learning Objectives

This project demonstrates:

* DOM selection with `querySelectorAll()`
* Event handling using `addEventListener()`
* Working with `classList`
* Toggling CSS classes
* Updating HTML content with `innerHTML`
* Iterating through elements using `forEach()`

## Future Improvements

* Save favorite selections using Local Storage.
* Add animations when toggling the heart.
* Display the total number of favorite items.
* Load items dynamically from an array or API.

## Author

**Collins Mwangi**

Software Engineering Graduate | Passionate about JavaScript, Web Development, and building interactive user interfaces.
