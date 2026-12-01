# Christmas Slots at LuckyPop Casino

Christmas Slots is a take home assessment project for a global casino site. LuckyPop is a fictional casino brand. All coins are play money and no real payments are taken.

**Play it here:** [natams.github.io/LuckyPop-Christmas-Slots](https://natams.github.io/LuckyPop-Christmas-Slots/)

## Goals

**Objective:** build a seasonal slot that brings players back every day of December and gives them tools to turn a near miss into a win.

**Requirements**

* A 5 reel slot with a clear table of winning combos, where higher bets pay more
* A daily return mechanic for the Christmas season
* Player tools that help win, earned daily or bought in a shop
* A first session flow and an out of coins moment
* Mobile first, and all content editable without touching the code

## What I delivered

### The slot

* 5 reels, 3 rows and 20 paylines. Wins pay left to right from the first reel: 3 in a row for every symbol, and already 2 in a row for the Present, Santa hat and Wild. About half of all spins win something.
* 7 paying symbols, each with its own payout for 3, 4 and 5 in a row (and 2 for the top three). Every payout scales with the bet (10, 20, 50 or 100 coins), and the Winning Combos table and the jackpot meters update live.
* The Christmas tree is Wild, and 3, 4 or 5 Bonus snowflakes anywhere give 5, 8 or 12 free spins.
* A real casino control panel: total bet with plus, minus and Max, a round spin button and a win display.
* Winning lines are drawn across the reels, with a win banner, confetti and coin rain for big wins.

### Hold and Win

* Gold coins land on the reels with a value on them. Land 6 or more in one spin and Hold and Win starts.
* The coins lock in place and every other spot empties. The player gets 3 respins, and each new coin that lands resets the respins to 3, so a lucky round keeps going and the win keeps growing.
* Coins pay 1, 2, 3, 5 or 10 times the bet, and filling all 15 spots doubles the total.
* It triggers about once every 100 spins.

### Jackpots

* Four jackpots sit under the game title: Grand (50 times the bet), Major (20 times), Minor (10 times) and Mini (5 times). At the top bet of 100 that is 5,000, 2,000, 1,000 and 500 coins.
* Jackpots are the heart of the game. Glowing jackpot symbols land on more than 1 spin in 4, in proportion: a Mini about every 5 spins, a Minor about every 15, a Major about every 37 and a Grand about every 115.
* Each symbol lights up a dot under its jackpot. Light every dot (4 Mini, 5 Minor, 5 Major or 6 Grand) to win that jackpot plus Jackpot Spins: 2 free spins for the Mini, 3 at 2x for the Minor, 5 at 2x for the Major and 8 at 3x for the Grand.
* The dots are saved between visits, so players come back to finish a jackpot they nearly filled.
* On average the Mini pays about every 22 spins, the Minor about every 80, the Major about every 190 and the Grand about every 680.

### Game tools

Inspired by the boosters in match 3 games: when a spin is close, a tool can turn it into a win. Any extra win a tool creates is paid straight away.

* **Freeze:** before a spin, tap reels to freeze them. Frozen reels keep their symbols while the others spin. Each frozen reel uses one Freeze.
* **Respin:** pick one reel and spin it again while the other reels stay in place.
* **Wand:** turn any symbol into a Wild.
* **Bomb:** blast a symbol and its neighbours, and new symbols drop in.

### Road to Christmas calendar

* 25 gifts in glass capsules along a winding glass pipe, over a glow of out of focus Christmas lights.
* The pipe glows gold from day 1 down to today. When a new day arrives, the glow flows down the pipe to the new capsule, which pulses until it is opened. Day 25 is the biggest capsule and the biggest prize.
* Opening a gift makes it burst out of its capsule and reveals the prize. Opened capsules show their prize, and missed ones stay grey, so there is a reason to come back every day.
* Gifts hold coins, free spins and game tools, growing through the month, with the biggest bundle of all on Christmas Day, day 25.
* The Christmas Day gift grows with loyalty. Open 20 or more gifts before day 25 for the full gift, 10 or more for the half gift, or get a small gift otherwise. The levels are set in `#grand-tiers` in `index.html`.
* When today's gift is waiting, a popup says so on arrival, with Open calendar and Later buttons. It shows once per day, until the gift is opened.
* From December 1st to 25th the calendar follows the real date. The rest of the year, each player's calendar starts on the day they first play.

### Look and feel

* Navy and Christmas colours: a full width frosted header with the logo, balance, calendar, shop and account buttons, dark navy panels over a snowy village photo, a snow topped game panel, a marquee with chasing bulbs around the title and jackpots, a leaf garland with hanging baubles above a gold framed reel window, Grand, Major, Minor and Mini jackpot plaques, one control bar with a big red spin button and round green tool buttons.
* Rendered, glossy symbols on deep navy reels.
* The LuckyPop Casino logo and a red and gold Christmas Slots title in Cinzel Decorative, built into the image.
* Gentle falling snow with gold glitter and a light string across the top.
* On desktop the game always fits one screen, with the reels sized to the height of the window, and Winning Combos sits beside it at the same height. On mobile the reels use the full width and Winning Combos sits under the game in a section that opens with a tap.
* Fonts from Google Fonts: Montserrat for headings and numbers, matching the LuckyPop logo, and Inter for everything else.

### Sound

* Sound effects made with the Web Audio API, with no audio files: a reel whirr that lasts the whole spin, a tick as each reel stops, chimes for wins that grow with the win size, a ding for each Hold and Win coin, a sparkle for jackpot symbols and a fanfare for jackpots and calendar gifts. The spin sound plays the moment Spin is pressed, the audio starts up on the first tap, and the reels wait for the device's audio delay so sound and motion stay in step.
* A sound button in the header turns it on or off, and the choice is saved.

### Casino frame

* LuckyPop Casino logo with Login and Signup in a frosted navy header. Accounts are not connected in this build, so the forms show a message and store nothing.
* The LuckyPop emblem is the favicon.
* A shop with two tabs. Boosts for coins lets players spend their coin balance on Freezes, Respins, Wands and Bombs, one at a time or in packs of 5 at a discount. Christmas bundles shows three real money style bundles as a demo: choosing one shows a message, takes no payment and adds nothing. The shop and calendar open as centred popups.
* A casino style footer with an 18+ badge, responsible gaming links and a clear note that this is not a real casino game.
* A welcome gift for new players of 1,000 coins, 2 Freezes, 1 Respin, 1 Wand and 1 Bomb, and an out of coins popup that points to the calendar and the shop.

## Swapping in your own artwork

Every picture is a separate file in `img`, so it can be replaced with painted or rendered artwork without touching the code. Keep the same file name.

* Slot symbols: `gingerbread.png`, `candycane.png`, `bell.png`, `bauble.png`, `gift.png`, `santahat.png`, `tree.png` (Wild) and `snowflake.png` (Bonus). Square PNGs with a transparent background work best, at least 240 by 240 pixels.
* Coins: `coin_gold.png` for value coins, and `coin_red.png`, `coin_blue.png` and `coin_purple.png` for the Mini, Minor and Major jackpot coins. The value is written on top by the game, so leave the centre of the coin plain.
* Favicon: `favicon.png` and `favicon.ico` in the main folder.
* Game title: `game_title.svg`. Casino logo: `logo.svg`.
* Backgrounds: `bg_village.jpg` behind the page (a wide landscape image works best) and `bg_calendar.jpg`, a close up of a Christmas tree with red and gold baubles and warm lights, behind the calendar (a tall image works best).
* Calendar background: `bg_calendar.jpg`.
* Decorations: `snow_mid.svg`, `snow_left.svg` and `snow_right.svg` along the top of the game panel and over its corners, and `garland.svg` above the reels.
* Calendar: `capsule.svg`, plus the presents `gift_red.svg`, `gift_green.svg`, `gift_blue.svg`, `gift_purple.svg`, `gift_pink.svg`, `gift_teal.svg` and `gift_gold.svg`.
* Tools: `tool_freeze.svg`, `tool_respin.svg`, `tool_wand.svg` and `tool_bomb.svg`.

## The numbers

I tuned the paytable, the symbol weights, the coin values, the respin odds and the jackpots with a simulation of 300,000 spins. Because this is a play money demo, it is tuned for player satisfaction rather than for the house: spins return about 129% of what is bet, so balances grow as people play. About half of all spins win something and about 1 in 4 pays back the bet or more, Hold and Win starts about every 100 spins and a jackpot pays about every 15 spins. A real money version would bring the line wins down to bring the return under 100%.

## Files

* `index.html`: the page and all content, including every message, the symbols with their weights and payouts, the coin values and jackpots, the 25 calendar prizes, the shop items and the main settings in the data attributes on `#app`
* `style.css`: the design, mobile first
* `script.js`: the game
* `img`: the background photo, logos, symbols, coins, tools, presents and decorations
* `favicon.png` and `favicon.ico`: the LuckyPop emblem
* `og-image.jpg`: the 1200 by 630 preview image shown when the link is shared on WhatsApp, LinkedIn and other apps

## Try it

Play at [natams.github.io/LuckyPop-Christmas-Slots](https://natams.github.io/LuckyPop-Christmas-Slots/), or open `index.html` in a browser. Add these test codes to the end of the address:

| Test code | What it does |
|---|---|
| `?new` | Starts again as a brand new player. Clears coins, tools, calendar progress and jackpot dots, and shows the welcome gift. |
| `?hold` | The next spin lands 7 coins and starts Hold and Win. Works once per page load. |
| `?jp=mini` | Every spin lands a Mini jackpot symbol, so you can watch the dots fill and the jackpot pay out. Also works with `minor`, `major` and `grand`. |
| `?day=12` | Previews the calendar on that day, from 1 to 25. Use `?day=25` for the big Christmas Day gift. |

Codes can be combined with `&`, for example `?new&day=1`, `?jp=grand&day=25` or `?hold&jp=mini`.

Tips:

* Jackpot dots are saved, so `?jp=grand` takes 6 spins to fill the Grand. Use `?new` first for a clean count.
* `?day` only previews the calendar, but a gift opened on a preview day still counts as opened.

## Next steps

[Write your own notes here: what you would test next, such as tool prices or how many tools the calendar gives, and what you would measure, such as daily return, tool use and shop conversion.]

Play money only. No real payments are taken, and prizes have no cash value.
