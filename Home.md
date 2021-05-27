# Background
In its simplest form, a capital gain is equal to the proceeds received when selling an equity, minus the original cost of the equity. 
The first part is fairly easy to calculate, it's more complex to figure out the 2nd part (original cost).
For tax purposes, a running total of the Adjusted Cost Base (ACB) needs to be calculated.

# Buy
When you buy shares, the total ACB is recalculated to be the previous total ACB, plus the total cost of the new shares, plus any transaction costs:
```
[Previous Total ACB] + ([Share Price] x [Number of Shares Purchased]) + [Transaction Costs]
```

# Sell
When a sale transaction occurs, the new total ACB must be reduced from the previous one based on the proportion of shares that are sold:
```
[Previous Total ACB] x (([Previous Number of Shares] – [Number of Shares Sold]) / [Previous Number of Shares])
```

# The capital gain (or loss)
The capital gain/loss from a sale is calculated by taking the proceeds of the sale (less transaction costs) and subtracting the ACB per share multiplied by the number of shares sold:
```
([Share Price] x [Number of Shares Sold] – [Transaction Costs]) – (([Total ACB] / [Previous Number of Shares]) x [Number of Shares Sold]) 
```
# Journaling
On Questrade, the journaling process shows up as two "BRW" transactions, one where the quantity is subtracted from one currency and one where the quantity is added in the other currency. There is no transactions fees, so there is no impact on ACB; however, it does make new equity (w/ new currency) appears to be come out of nowhere.