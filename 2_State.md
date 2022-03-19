# State

## Prompt

What should we keep track of?

What are some variables we will need?

How can we represent state of the game?

## DOM Variables

- `TILES_NODES`: all the tiles. (i.e. `document.querySelectorAll('.tile')`)
- `KEYBOARD_NODES`: all the keys (i.e. `document.querySelectorAll('[data-key]')`)

## Global Variables

- `WORD_LENGTH` = 5
- `MAX_ATTEMPTS` = 6
- `ANSWER` = “totem”
- `WORD_LIST` = [“apple”, “...”, ...]
- `TILES` = [“h”, “e”, “l”, “l”, “o”, ..., “a”, “p”, “p”, “l”, “e”, “”,  “”, ..., “”]
- `RATING` =

```js
{
    absent: 0,
    present: 1,
    correct: 2,
}
```

- `STATE` =

```js
{
    attempts: ["hello", "total", "world", "apple", "", ""],
    attempt_index: 3,
    evaluation: [
        ["absent", "present", "absent", "absent", "present"],
        ["correct", "correct", "correct", "absent", "absent"],
        ["absent", "correct", "absent", "absent", "absent"],
    ],
    status: "in-progress",
    timestamp: "2022-03-19T11:18:01.375Z",
}
```

## Visualize

[[/images/state.png|visualize state]]
