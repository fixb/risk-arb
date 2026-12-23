# Risk arb calculator

Expected return of a merger arbitrage deal (cash, stock or mixed), from three weighted scenarios:

- **Break**: x%, the stock falls back to a given price
- **Bump**: y%, the offer is raised by Y%
- **Base case**: z = 100 − x − y, at the offer price

Once the offer is final, switch to **Final offer**: the bump disappears and only go / no-go remains.

Stock and mixed deals can be run **Long + short** (acquirer shorted at the exchange ratio) or **Long only**.

The page derives the closing probability, net and annualized expected return, breakeven, maximum purchase price, the exit price (above which waiting for the end no longer pays) and a sensitivity table.

Live page: https://fixb.github.io/risk-arb/

Everything is in `index.html`, with no build step: open the file in a browser. Inputs stay in the browser.

The starting figures are fictional. This is a calculation tool, not investment advice.
