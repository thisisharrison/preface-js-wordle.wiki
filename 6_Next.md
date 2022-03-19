# Next Game

To have a new game everyday, or every minute, or every 5 minute etc., we can define an `ANSWER_INDEX`. This will index into our `WORD_LIST` to get today's answer.

We define the first game ever played to be Jan 1, 2022. That will be `new Date(2022, 0, 1)`. We use `getTime` to get the date in ms.

We can then subtract today's date with first game date.

We convert this into days. Because this is in milliseconds, we can divide 1000 to return to seconds. Divide 60 to get minutes. Divide 60 again to get hours. Divide 24 to get days.

This will be a number with decimals. So `Math.floor` can return a whole number to use.

We index using this number.

```js
const offsetFromDate = new Date(2022, 0, 1).getTime();
const msOffset = Date.now() - offsetFromDate;
const dayOffset = msOffset / 1000 / 60 / 60 / 24;
const ANSWER_INDEX = Math.floor(dayOffset);
const ANSWER = playable[ANSWER_INDEX];
```
