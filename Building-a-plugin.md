## Summary

The `Eth2DaiDirectService` normalizes the syntax across different types of trades, so the main functionality is represented simply by `sell` and `buy`. The difference between these two functions is the value defined explicitly as a parameter; for example, a user might want to `sell` one hundred Dai for however much ETH that Dai can buy.

**The valid token symbols for either side of any trade are `'ETH'`, `'WETH'`, `'PETH'`, and `'DAI'`.**

___

* `sell` takes three parameters: the `sellToken` (string), the `buyToken` (string), and the `amount` (string or number)

```js
maker.service('exchange').sell('ETH', 'DAI', '1');
```

* `buy` takes three parameters: the `buyToken` (string), the `sellToken` (string), and the `amount` (string or number)

```js
maker.service('exchange').buy('DAI', 'ETH', 150);
```

____

The service can also query the OTC contract for the buy amount for a supplied pay amount and the pay amount for a supplied buy amount. If the price of the exchange deviates from this estimate by more than a configurable `slippage limit`, the trade will be reverted.

___

* `getBuyAmount` takes three parameters: `buyToken` (string), `sellToken` (string), and `sellAmount` (string or number)

```js
const amount = await maker.service('exchange').getBuyAmount('DAI', 'ETH', 150);
```

* `getPayAmount` takes three paramaters: `sellToken` (string), `buyToken` (string), and `buyAmount` (string or number)

```js
const amount = await maker.service('exchange').getPayAmount('ETH', 'DAI', '1');
```

* `setSlippageLimit` takes one parameter: `limit` (float). **The default slippage limit is 0.02, or 2%**.

```js
maker.service('exchange').setSlippageLimit(0.05);
```
___

