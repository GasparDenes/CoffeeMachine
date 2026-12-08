# Coffee machine simulator

A terminal coffee machine: pick a drink, insert coins, get coffee — or ask for a report on the remaining resources.

## Features

- Three drinks (espresso, latte, cappuccino) with their own ingredient list and price
- Coin handling with change calculation, backed by `calc_coins()` in `functions.py`
- Tracks water, milk and coffee levels and refuses orders that would run out of stock
- `report` command prints current resources and profit, `off` shuts the machine down

## Run

```bash
python3 main.py
```

## Example

```
What would you like? (espresso/latte/cappuccino): latte
Please insert coins.
how many quarters?: 10
...
Here is $0.50 in change.
Here is your latte. Enjoy!
```

## Built with

Python 3, split into `main.py` (machine loop) and `functions.py` (helpers).
