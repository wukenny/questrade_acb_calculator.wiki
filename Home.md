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
# Norbert’s gambit
Many investors perform the gambit in an RRSP account, but if you’re swapping currencies in a non-registered account, the swing of the currency exchange rate will make calculating of capital gain/loss tricky. To further complicate things, because both the purchase and sale need to be reported in Canadian dollars that means any transaction in DLR.U needs to be converted from USD back to CAD.

On Questrade, the journaling process shows up as two "BRW" transactions, one where the quantity is subtracted from one currency and one where the quantity is added in the other currency. There is no transactions fees, so there is no impact on ACB; however, it does make new equity (w/ new currency) appears to be come out of nowhere.

# Reference
[https://www.adjustedcostbase.ca](https://www.adjustedcostbase.ca/blog/calculating-adjusted-cost-base-for-foreign-currency-cash/)

[order-of-transactions-for-calculating-adjusted-cost-base](https://www.adjustedcostbase.ca/blog/order-of-transactions-for-calculating-adjusted-cost-base/)