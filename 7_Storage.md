# Storage

We want to save our game progress. If we close the browser and return to it. We want to see the same game.

We can use `localStorage` for this. We will need to save our `STATE`.

When user opens the game, we will want to see if a previous game exists in storage. If it does, then we want to use it.

```ts
/** Game start logic */
function startGame() {
    buildArtifacts();
    const prevGame = loadFromStorage("@@@PREFACE_WORDLE_GAME", initialState, isGameValid);
    reloadGame(prevGame);
    STATE = prevGame;
    window.state = STATE;
    startInteraction();
}

/** Load previous game conditionally */
function loadFromStorage(key: string, initialItem: State | Statistic, shouldRender?: (state: State) => boolean) {
    const item = localStorage.getItem(key);
    // if no item, save to storage an initial state of the game
    if (!item) {
        saveToStorage(key, initialItem);
        return initialItem;
    }
    const parsedItem = JSON.parse(item);
    // if we didn't pass a function to check if we should render, just return it
    if (!shouldRender) {
        return parsedItem;
        // only return it if the function we passed is true
    } else if (shouldRender(parsedItem)) {
        return parsedItem;
    } else {
        // return initial state if game is not longer valid
        return initialItem
    }
}
```

However we will need to check if this game has expired as well.

```js
function isGameValid(state) {
    const { timestamp } = state;
    return isToday(timestamp);
}

function isToday(timestamp) {
    const today = new Date();
    const check = new Date(timestamp);
    // it checks like 'Sat Mar 19 2022' === 'Sat Mar 19 2022', which would be true
    return today.toDateString() === check.toDateString();
}
```

We need to save the game to storage if we want to load it.

```ts
/** Save game */
function saveToStorage(key: string, item: any) {
    localStorage.setItem(key, JSON.stringify(item));
}
```
