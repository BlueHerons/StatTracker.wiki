# Leaderboards

## How is the weekly leaderboard calculated?

The weekly leaderboards in Stat Tracker are not a rolling 7 days, like they are in the Ingress app. They use a standard calendar week, which begins on _Monday_ and ends on _Sunday_. Every Monday, the "This Week" leaderboard resets.

In a nutshell, an agent's submission on Sunday becomes "0" for the following week. That is, if an agent has 8,675,309 AP on Sunday, and 8,675,500 AP on Monday, we take the difference of those to determine what the value is for the weekly leaderboard:

    Monday          Sunday           Weekly gain
    8,675,500 minus 8,675,309 equals 191

When Tuesday comes around, and the agent submits again, they now have 8,675,800 AP

    Tuesday         Sunday           Weekly gain
    8,675,800 minus 8,675,309 equals 491

This process repeats for each day in the week. The total on the Sunday of the previous week is always subtracted from the agent's last submission this week.

### But, what happens if an agent does not submit on a Sunday?