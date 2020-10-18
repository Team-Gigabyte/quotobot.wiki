# The Official Guide to Quotobot
## Use the prefix `~` or mention the bot (the bot works in DMs too)
## List of Commands so far:
(capitalization doesn't matter)
- `randomquote`, `randquote`, `rquote`, `quote`: Prints a random quote
- `ping`: Prints "Pong!"
- `weather`: Gets the weather. All of these commands work, assuming the prefix is `~`:
  - `~weather New York` (prints in metric)
  - `~weather imperial Mexico City`
  - `~weather metric Paris,us` (tells it to get the weather for Paris in the US, not the one in France)
  - You'll need to wait some time between weather queries (at the moment, it's 2 seconds)
- `stock ABCD`, `stocks ABCD`: Pulls up the stock price for whatever stock (in this example, ABCD). Note that CFD indices (such as `^N225`) aren't supported, and support for crypto prices and other stuff is in the works.
  - You'll need to wait some time between stock queries (at the moment, it's 2 seconds)
- `amiadmin`: Returns if you have the administrator permission in the current server. (See what happens if you run it in a DM!)
- `help`: Brings up a hyperlink to the commands list