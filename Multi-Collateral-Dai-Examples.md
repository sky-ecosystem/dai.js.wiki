## Setup

MCD support in Dai.js is currently implemented as a plugin. This may change in the future. For now, you include the plugin in a Maker instance like this:

```js
import McdPlugin from '@makerdao/dai-plugin-mcd'
import Maker from '@makerdao/dai'

const maker = await Maker.create('http', {
  // the usual configuration options go here...
  plugins: [
    [McdPlugin, {}] // the second argument can be used to pass options to the plugin
  ]
});
```

### Look up information on vaults created in the [Oasis Borrow](https://oasis.app/borrow) UI

```js
const manager = maker.service('mcd:cdpManager')
const proxyAddress = maker.service('proxy').currentProxy()
const data = await manager.getCdpIds(proxyAddress) // returns list of { id, ilk } objects
const vault = await manager.getCdp(data[0].id)
console.log([
  vault.collateralAmount,
  vault.collateralValue, // value in USD given current price feed values
  vault.debtValue,
  vault.collateralizationRatio,
  vault.liquidationPrice
].map(x => x.toString())
```
The values in the array above are [[Currency units]].