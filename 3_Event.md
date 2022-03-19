# Event

## Enter letters to tiles

We can do so by typing and pressing the buttons.

So we need to have event listeners for `click` and `keydown`. Instead adding event listeners to all the buttons, apply one listener to the parent `div` containing all the keys, ie. `KEYBOARD`.

```js
/** Bind events */
function startInteraction() {
    KEYBOARD.addEventListener("click", handleClickEvent);
    document.addEventListener("keydown", handlePressEvent);
}

/** Unbind events during animation */
function stopInteraction() {
    KEYBOARD.removeEventListener("click", handleClickEvent);
    document.removeEventListener("keydown", handlePressEvent);
}
```

## `handleClickEvent`

We can get the key from `data-key`.

```js
/** Button click events */
function handleClickEvent(event) {
    const button = event.target;
    let key = button.dataset.key;
    pressKey(key);
}
```

## `handlePressEvent`

We can get the key from `KeyboardEvent`. We should ignore those special keys.

```js
/** Keyboard press events */
function handlePressEvent(event) {
    if (event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) {
        return;
    }
    const key = event.key;
    pressKey(key);
}
```

## `pressKey`

We need to do some conditional checks.

The logic is like this:

[[/images/keyEvent.png|key event logic]]

### Few pointers

Use the TILES string array to find first index that is an empty string. That is the index which we will add the key. `next - 1` would be the key to remove on Delete or Backspace.

**BUT** if there is no empty string (ie. all 30 tiles are filled), `findIndex` returns -1. So set next to `TOTAL_TILES`.

```js
let next = TILES.findIndex((_) => _ === "");

if (next === -1) {
    next = TOTAL_TILES;
}
```
