# Ace Odds Explorable
``` bash
Have you ever wondered when are the chances of pulling an Ace better than flipping a coin??
```
This explorable presents an explanation of how cards keep track of every card you take out from the deck in a memory-based manner, altering your odds of drawing an Ace as the pile gets smaller. Just slide and play around and see when the deck starts beating the coin-flip chance. 

<img width="1540" height="862" alt="image" src="https://github.com/user-attachments/assets/68d8c54a-9753-4df6-b36b-9c8070178847" />

## Features Inside

1. **Drawing Cards and Watching the Odds**: In this section, you can draw either 1 card or 5 cards from the top of a shuffled 52 card deck. Once you click **New Deck**, controls will get locked on till the end of the round.
2. **Sliding away non-aces:** You can move slider (from 0 to 48) and see how many cards left in the deck = 52 – removed ones. The point where there are 4 non-aces left and only 8 aces is marked at 44.
3. **Draw two cards and compare your performance with odds based on math.**
4. **High and Low Bet:** The bet goes on until you either achieve 150, lose chips, or you draw the last card. You can click **New Deck** anytime.

## What Happens in Every Section

Every interactive experience is the same in terms of learning trajectory. At the beginning you observe the shift, then drag the handle, and finally test your assumption against real outcomes. 

- **1. Draw cards and observe the probability:** An opportunity to study deck memory since Ace cards are not moving, while the others are removed from the remaining.
- **2. Drag the leftover cards:** Provides you with the opportunity to isolate the exact turning point (4/8 = 50%) as opposed to random removal.
- **3. Draw two cards:** Dismisses the addition fallacy of 7.7%+7.7% while letting you use 100 trial cycles.
- **4. Make a low or high bet:** Enables you to use leftover cards for the edge in betting and conclude it either bust, hit or empty deck until a reshuffle.
- **5. Used math:** Helps you find out why there are certain bars and counters through calculating it.

## Inspiration
I have always loved probability and card games, this thought came to me when I was playing with my friends.

### AI usage
Since it was my first time building an explorable on my own, I used the AI to assist me with the probability formulas, live odds updates, the card drawing helper functions (makeDeck, makeCardBox), and starter layout.

``` bash
Its built on just simple HTML, CSS and JavaScript in an index.html file
```
