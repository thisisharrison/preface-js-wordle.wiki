# Template

## Important things about the template

As the HTML and CSS file will show, we will use a mix of `class` and `data-attributes` for our styling and animation.

Important to know what these data-attributes are and what will they do:

Student could change the HTML and see what the animation, status looks like.

- `data-key`: The buttons on the keyboard. We can get the letter being pressed.
- `data-status`:
  - `empty`: Empty tile
  - `tbd`: Non-evaluated tile
  - `correct`: Green tile, keyboard key
  - `present`: Yellow tile, keyboard key
  - `absent`: Grey tile, keyboard key
- `data-animation`:
  - `pop`: When filling a tile with a letter
  - `flip`: When evaluating a word
  - `shake`: When word does not exist
  - `bounce`: When word is correct

### Tiles

[[/images/class_and_status.png|class and status]]

### Keyboard

[[/images/keyboard.png|keyboard]]

### Pop

[[/images/pop.gif|pop]]

### Flip

[[/images/flip.gif|flip]]

### Bounce

[[/images/bounce.gif|bounce]]

### Shake

[[/images/shake.gif|shake]]

## Beginners

Template will have contained the tiles and keyboard in HTML.

CSS is already written and linked in the HTML.

## Intermediate and Advanced

The main `div` in the HTML file are:

```html
<div id="app">
    <div id="game">
    <div id="board-container"></div>
    <div id="keyboard-container"></div>
    </div>
</div>
```

Students will need to `createElement` in JavaScript to construct the tiles and keyboards.

**Why can't they hardcode it in HTML?**

Because this way they can change the word length and max attempts through JavaScript.

### Pointers

- We want to keep track of TILE_NODES, KEYBOARD_NODES. This is why not only we need to create these elements. We also want to push these elements to their arrays.

### Constructing the tiles and keyboards

```js
const WORD_LENGTH = 5;
const MAX_ATTEMPTS = 6;
const TILES = Array.from({ length: WORD_LENGTH * MAX_ATTEMPTS });
const TILE_NODES = [];

function buildBoard() {
    const wrapper = document.createElement("div");
    wrapper.id = "board";
    let row = document.createElement("div");
    row.className = "row";
    TILES.forEach((_, i) => {
        if (i % LENGTH === 0 && i !== 0) {
            wrapper.appendChild(row);
            row = document.createElement("div");
            row.className = "row";
        }
        const tile = document.createElement("div");
        tile.className = "tile";
        tile.dataset["status"] = "empty";
        TILES_NODES.push(tile);
        row.appendChild(tile);
    });
    wrapper.appendChild(row);
    document.querySelector("#board-container").appendChild(wrapper);
}

const KEYBOARD = document.createElement('div');
KEYBOARD.id = "keyboard";
const KEYS = ["qwertyuiop", "asdfghjkl", "↵zxcvbnm←"];
const KEYBOARD_NODES = [];

function buildKeyboard() {
    for (let i = 0; i < KEYS.length; i++) {
        let keys = KEYS[i];
        const keyChars = keys.split("");
        const keyNodes = keyChars.map((key) => {
            const button = document.createElement("button");
            if (key === "↵") {
                button.innerText = "enter";
            } else if (key === "←") {
                button.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" height="24" viewBox="0 0 24 24" width="24"><path fill="var(--color-tone-1)" d="M22 3H7c-.69 0-1.23.35-1.59.88L0 12l5.41 8.11c.36.53.9.89 1.59.89h15c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm0 16H7.07L2.4 12l4.66-7H22v14zm-11.59-2L14 13.41 17.59 17 19 15.59 15.41 12 19 8.41 17.59 7 14 10.59 10.41 7 9 8.41 12.59 12 9 15.59z"></path></svg>`;
            } else {
                button.innerText = key;
            }
            button.setAttribute("data-key", key);
            return button;
        });
        const row = document.createElement("div");
        row.className = "row";
        KEYBOARD_NODES.push(...keyNodes);
        if (i === 1) {
            const leftHalf = document.createElement("span");
            const rightHalf = document.createElement("span");
            leftHalf.className = "half";
            rightHalf.className = "half";
            const newKeyNodes = [leftHalf, ...keyNodes, rightHalf];
            row.append(...newKeyNodes);
        } else {
            row.append(...keyNodes);
        }
        KEYBOARD.append(row);
    }
    document.querySelector("#keyboard-container").appendChild(KEYBOARD);
}
```
