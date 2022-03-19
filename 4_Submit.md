# Submit

## Prompt

A series of events happen on submit. Can you list them all?

### Valid attempt

1. The tiles of current attempt "flips" one by one.
2. During this flip, it also changes the color to green, yellow or grey.

[[/images/flip.gif|flip]]

3. While tiles are flipping, the keyboard also changes color, one by one.

[[/images/keyboard.gif|keyboard]]

### Invalid attempt

1. The tiles will shake and alert you the word does not exist.

[[/images/shake.gif|shake]]

### Winning attempt

1. The tiles go through the same process as Valid attempt (see above).
2. The tiles will bounce.
3. An alert will tell you how smart you are.

[[/images/bounce.gif|bounce]]

## Code

### `submitAttempt`

When we submit, we first check if attempt is in `WORD_LIST`. Remember to return!

```js
function submitAttempt(attempt) {
    if (!WORD_LIST.includes(attempt)) {
        alert(`${attempt} not in word list`)
        return;
    }
```

Otherwise, it is a valid word. So we should evaluate it. We can store our evaluation in an array, which we will save in our `STATE.evaluations`.

```js
function evaluateWord(string) {
    const evaluation = ANSWER.split("").map((char, i) => {
        if (string[i] === char) {
            return "correct";
        }
        if (ANSWER.includes(string[i])) {
            return "present";
        }
        return "absent";
    });
    return evaluation;
}
```

We should also update other variables in our `STATE`.

```js
if (ANSWER === attempt) {
    STATE.status = "win";
} else if (attempt_index === MAX_ATTEMPTS - 1) {
    STATE.status = "lose";
} else {
    STATE.attempt_index += 1;
}
```

### `paint` (called in `paintGame`)

We could then paint our game.

We want to get the `tileIndex`. This is different from the `index` should is the `attempt_index` (only possibilities are 0 - 5). We know the tile indices of all the attempts - 0, 5, 10, 15, 20, 25. They are multiple of 5.

In a for-loop, we will go up to `tileIndex + WORD_LENGTH`.

To get index into the `evaluation` and `TILES_NODES`, we use `%`. Let's say `tileIndex` is 5. `5 % 5` = 0. `6 % 5` = 1. `7 % 5` = 2.

Using modulo, we can change back to 0-based counting, to index into the evaluation array and also to time out animation delays.

`animationDelay` will stagger the flip.

`onanimationStart` is called when the flip begins. The flip is 500ms long. In the middle of the flip (250ms), we should change the color of the tile with `dataset['status']` and key with `paintKey`.

On the last tile of the attempt, we want to set `onanimationEnd` event listeners. It should `bounce` if `STATE.status` is `win`, or alert the user the correct word if status is `lose`.

```js
function paint(index, evaluation) {
    const tileIndex = index * WORD_LENGTH;
    const length = tileIndex + WORD_LENGTH;

    for (let i = tileIndex; i < length; i++) {
        const charIndex = i % WORD_LENGTH;
        const status = evaluation[charIndex];
        const key = TILES_NODES[i].textContent!;
        TILES_NODES[i].dataset["animation"] = "flip";
        TILES_NODES[i].style.animationDelay = `${charIndex * 400}ms`;
        TILES_NODES[i].onanimationstart = () => {
            setTimeout(() => (TILES_NODES[i].dataset["status"] = status), 250);
            setTimeout(() => paintKey(key, status), 250);
        };
        if (i === length - 1 && STATE.status === "success") {
            TILES_NODES[i].onanimationend = bounce;
        }
        if (i === length - 1 && STATE.status === "fail") {
            TILES_NODES[i].onanimationend = () => {
                alert(`The word was ${ANSWER.toUpperCase()}`);
            };
        }
    }
}
```

### `paintKey`

With a key (eg. `'h'`) and a status (eg. `'present'`). We can find node from our `KEYBOARD_NODES` matching the key.

We need to check if the rating of this status is better than the status in the button at the moment.

As a reminder, `RATING` looks like this: `{absent: 0, present: 1, correct: 2}`. We simply have to check if current status ('present') is better than previous status using the dictionary. If it is, replace the status, otherwise, return.

```js
function paintKey(key, status) {
    const node = KEYBOARD_NODES.find((button) => {
        const char = button.innerHTML;
        return char === key;
    });
    const prevStatus = node.dataset["status"];
    if (prevStatus && RATING[prevStatus] > RATING[status]) {
        return;
    } else {
        node.dataset["status"] = status;
    }
}
```
