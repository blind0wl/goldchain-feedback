# Goldchain changelog

What changed in each version for testers, newest first. A number such as #4 is the report that led to the change.

## 1.8.3 · 1 January 2027

**New**
- The version you are running shows beside **Feedback** at the top of the Auction House window and `/gc`.
- **Watching** now finds dips by itself. **Found by Goldchain** lists those that pass every test, and **Did not pass** says which test the others missed. Those that pass are in **Deals** and **Next up** too, so you no longer need to watch an item to get its dips. A dip needs at least five earlier ones on three different days, most of which recovered, and after a hotfix or new recipe changes an item, it starts again. This replaces **Dips often** and **Suggested to watch**.
- Goldchain checks every item that sells daily for dips, and manages that itself. **You watch** holds only items you chose: watches you made from its suggestions, without a price or an amount to keep, no longer show there.
- Right-click an item to **Watch** it or **Stop watching**.

**Improved**
- Deals has a **Total profit** column: what the whole suggested amount should make.
- Deals and Next up leave out anything that makes less than 1g in total. Cheap goods count by the whole purchase, so bulk buys stay. Change it under **Settings → Thresholds**.
- **Watching** says Buy far less often. Unless you set your own price or a number to keep, it now waits for a dip that should make at least 30% and has little stock listed.
- Deals no longer checks prices by itself when you open it. Click an item to update just that one, or press **Refresh** for all of them.

**Fixed**
- Deals shows flips and recipes again when there are hundreds of profitable crafts.
- Clicking an item in Deals, such as one under **Close to break-even**, no longer makes the list flicker and the item disappear. If it is sold out or too expensive now, its row stays and says so.
- Buying a bank bag slot no longer shows "GoldchainScan has been blocked" after you have used a mailbox. Bags that were open before you used it now close when you leave.

## 1.5.25 · 31 December 2026

**Improved**
- Merchant deals in Deals show the profit on every listing, and the panel beside them counts only what you are about to buy.
- Merchant deals only suggest buying listings at least 5% under what the merchant pays.

**Fixed**
- The 7D and 30D charts show prices for every item, not only craftable items and materials.
- The last row in Settings no longer runs off the bottom of the window.

## 1.5.22 · 31 December 2026

**Fixed**
- Sell no longer goes empty for a few seconds after you post, and it selects the next item to post in the order you see.

## 1.5.21 · 31 December 2026

This is the first stable version. Since the 1.3.7 test version:

**New**
- **Goldchain Helper** for Windows downloads current prices before you play and sends your Quick scans, so everyone's prices stay fresh.
- Every item's chart answers whether to buy it, with how many, the most to pay and why.
- The Chart tab lists what to buy now.
- **Refresh** on Deals and Sell checks every price on the tab at once.
- Right-click an item to keep all or some of it from being sold.
- The **Craft queue** window has a setting for using materials on your other characters.

**Improved**
- Goldchain no longer advises buys and crafts that would lose gold or that you cannot make.
- Stats leads with your total profit, split by where it came from.
- Sell counts what you already have listed when it suggests how many to post.
- The game freezes for much less time after each buy, post or sale.

**Fixed**
- Each random-suffix version of an item has its own cost, fees and name.
- Enchanting your own gear no longer counts as crafting that item.
- Opening the auction house no longer causes errors.
- When the game drops a purchase without sending it, you can press **Buy** again at once instead of waiting 12 seconds.
- **Watching** no longer says to sell an item that **Sell** is holding for your minimum price.
- Selecting a snipe that has become too dear no longer causes an error.
