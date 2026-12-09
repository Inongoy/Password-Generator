# Password-Generator

A page that generates a random password. You pick the length and which kinds of characters to use.

Live site: https://inongoy.github.io/Password-Generator/

## Why I built it
This was a JavaScript bootcamp challenge. It helped me practise reading form inputs and building a string from them.

## Features
- Length input, 12 by default. The input is set to 8 to 128.
- Checkboxes for uppercase letters, lowercase letters, numbers and special characters. All are on by default.
- Generate button that fills in the password.
- Copy to Clipboard button.
- Shows a message if no character type is selected.

Special characters used: `! @ # % ^ & * ( ) _ +`

## Built with
HTML, CSS and JavaScript. No libraries.

## Running it
```bash
git clone https://github.com/Inongoy/Password-Generator.git
cd Password-Generator
```

Open `index.html` in your browser.

## Usage
Set a length, choose the character types, press Generate, then press Copy to Clipboard.

## Known issues
- It uses `Math.random`, which is not meant for real security. Do not use it for important accounts.
- The 8 to 128 limit is only on the number input. The script does not check it, so a typed value outside the range can still be used.
- Copying uses `document.execCommand`, which is an old method that browsers may drop.
- It does not guarantee at least one character from each selected type.
