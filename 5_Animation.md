# Animation

You already saw how the flip animation works. The rest is pretty much the same.

In [Submit](4_Submit), we looked at `paint`. We should wrap this function call inside `paintGame`.

We want to `stopInteraction` and remove all event listeners for 500 times WORD_LENGTH ms. This allows the flip to finish and then user can start typing again.

```js
function paintGame(attempt_index, evaluation) {
    stopInteraction();
    paint(attempt_index, evaluation);
    setTimeout(() => {
        startInteraction();
    }, 500 * WORD_LENGTH);
}
```

## Shake

We apply the animation on the entire row. So with `TILES_ROWS` or `document.querySelector('.row')`, you can index to the attempt's row using `attempt_index`. **Remember** to `removeAttribute` after.

```js
function shake(attempt, attempt_index) {
    alert(`${attempt.toUpperCase()} not in word list`);
    TILES_ROWS[attempt_index].dataset["status"] = "invalid";
    TILES_ROWS[attempt_index].onanimationend = (event) => {
        if (event.animationName === "Shake") {
            TILES_ROWS[attempt_index].removeAttribute("data-status");
        }
    };
}
```

## Bounce

Bounce is same as flip. We multiply `WORD_LENGTH` and `attempt_index` to get the correct starting point in `TILES_NODES`. We for-loop 5 times.

In the last tile, we add `onanimationend` to alert user that they have won.

Your message can be simple. In Wordle, there's a different congratulation word based on how many attempts you took. You can simply use the `attempt_index` to index into an array like this:

```js
const CONGRATULATIONS = ["Genius", "Magnificent", "Impressive", "Splendid", "Great", "Phew"];
```

```js
function bounce() {
    const { attempt_index } = STATE;
    const start = attempt_index * WORD_LENGTH;
    const length = start + WORD_LENGTH;

    for (let i = start; i < length; i++) {
        TILES_NODES[i].dataset["animation"] = "win";
        TILES_NODES[i].style.animationDelay = `${(i % WORD_LENGTH) * 100}ms`;

        if (i === length - 1) {
            TILES_NODES[i].onanimationend = () => {
                alert(`${CONGRATULATIONS[attempt_index]}!`);
            };
        }
    }
}
```
