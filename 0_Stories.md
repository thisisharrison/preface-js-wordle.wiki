# User Stories

## Prompt

Ask students what do they see in the game.

What must happen in order for the game to proceed, win, or lose?

What interactions do you see?

What are the outcomes of these interaction?

## Game

As a user...

1. I can see the Game and make a guess (aka attempt).
2. I cannot keep typing my attempt beyond 5 letters.
3. I can keep making guesses for maximum 6 tries.
4. If guess does not exist in word list,
   1. I will see alert telling me it's not a valid word.
   2. The tiles will shake
   3. I cannot keep typing while tiles are animated.
5. If my guess is a valid word but the wrong word,
   1. I will see letters coloured in "present", "absent" or "correct" in the Game tiles
   2. The tiles will flip to show the colors.
   3. I cannot keep typing while tiles are animated.
   4. The colors will also appear on the keyboard.
   5. If the keyboard key was previously green, it does not get overwritten to yellow or grey.
6. If my guess is the right word,
   1. I will see an alert with a congratulation word.
   2. I cannot keep typing afterwards.
   3. The tile will bounce.
   4. I cannot keep typing while tiles are animated.
7. If I ran out of guesses,
   1. I will see an alert with the right word.
   2. I cannot keep typing afterwards.
8. Everyday should be a new word

## Stats

1. I can click on stats to see a modal
2. If I don't have a game in history, I will No Data presented.
3. I can see my stats if I have any games in history:
    1. Played: total played including Wins, Losses, and Unfinished games
    2. Win %: Total won games divided by Played
    3. Current Streak:
        1. If I skipped a day, it will reset to 0
        2. If I lost today's word, it will reset to 0
        3. If I haven't finished today's game, it will count current streak up to yesterday's win (if any)
        4. Otherwise it will count longest and latest streak
    4. Max Streak:
        1. It will count longest streak in history
    5. Guess Distribution: it will count distribution of tries for all won games
4. I can see the countdown of the Next Wordle
5. I can share the current game state (Win, Loss, or Unfinished)
