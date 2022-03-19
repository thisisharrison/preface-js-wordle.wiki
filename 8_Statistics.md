# Statistics

## Creating the `innerHTML`

Provide students the template functions. We can construct everything from `Stats`, which is a global variable we can set when the game loads.

We can call `updateStateModal` when the game is finished. But we have to bind our share button because the button will be a different one once you called `createSummary`.

```ts
function createSummary(stats: Statistic) {
    const summary = summaryTemplate(stats);
    const graphData = createGraphData(stats.guesses);
    const distribution = distributionTemplate(graphData);
    const footer = footerTemplate();
    return summary + distribution + footer;
}

function updateStatModal(stats: Statistic) {
    document.querySelector("#stat-modal-body")!.innerHTML = createSummary(stats);
    bindShareButton();
}

function bindShareButton() {
    const share = document.getElementById("share-button")! as HTMLButtonElement;
    share.addEventListener("click", createShareableSummary);
}
```

To update stats after the game ends, we need a function that calculates user's stats. We can get the previous stats from storage.

```js
function updateStats() {
    const prevStats = loadFromStorage("@@@PREFACE_WORDLE_STATS", initialStats);
    prevStats.gamesPlayed += 1;
    if (STATE.status === "success") {
        const newGuessCount = prevStats.guesses[STATE.attempt_index + 1] + 1;
        prevStats.gamesWon += 1;
        prevStats.winPercentage = Math.round((prevStats.gamesWon / prevStats.gamesPlayed) * 100);
        prevStats.guesses = { ...prevStats.guesses, [STATE.attempt_index + 1]: newGuessCount };
        prevStats.currentStreak += 1;
        prevStats.maxStreak += 1;
        prevStats.averageGuesses =
            Object.keys(prevStats.guesses).reduce((acc, cur) => {
                if (cur === "fail") return acc;
                return acc + prevStats.guesses[cur];
            }, 0) / WORD_LENGTH;
    } else if (STATE.status === "fail") {
        prevStats.guesses = { ...prevStats.guesses, fail: ++prevStats.guesses.fail };
        prevStats.currentStreak = 0;
        prevStats.winPercentage = Math.round((prevStats.gamesWon / prevStats.gamesPlayed) * 100);
        prevStats.maxStreak = 0;
    }
    saveToStorage("@@@PREFACE_WORDLE_STATS", prevStats);
    updateStatModal(prevStats);
}
```

### Caveat

Max streak is tricky. Aside from resetting to 0 when game is lost we can should set it to 0 when previous game is neither today nor yesterday - ie. user skipped a day.

```ts
function isYesterday(timestamp: Date) {
    const today = new Date();
    const yesterday = new Date();
    yesterday.setDate(today.getDate() - 1);
    const check = new Date(timestamp);
    return yesterday.toDateString() === check.toDateString();
}

document.addEventListener("DOMContentLoaded", () => {
    const prevStats = loadFromStorage("@@@PREFACE_WORDLE_STATS", initialStats);
    const prevGame = loadFromStorage("@@@PREFACE_WORDLE_GAME", initialState);
    const neitherTodayNorYesterday = !(isYesterday(prevGame.timestamp) || isToday(prevGame.timestamp));
    if (neitherTodayNorYesterday) {
        prevStats.maxStreak = 0;
        saveToStorage("@@@PREFACE_WORDLE_STATS", prevStats);
    }
```
