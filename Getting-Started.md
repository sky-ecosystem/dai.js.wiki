> 💡We are in the process of updating our documentation for Multi-Collateral Dai.  
> This page is for Single-Collateral Dai.
> For now, please check out [[Multi-Collateral Dai Examples]].

## **Installation**

Install the package with npm in your terminal:

`npm install @makerdao/dai`

Once it's installed, import the module into your project as shown on the right.

```javascript 
import Maker from '@makerdao/dai';
// or
const Maker = require('@makerdao/dai');
```
**UMD**

This library is also usable as a [UMD module](https://github.com/umdjs/umd), which you can build with `npm run build:frontend`.

```js 
<script src="./dai.js" />

<script>
Maker.create('http',{
    privateKey: YOUR_PRIVATE_KEY,
    url: 'https://kovan.infura.io/v3/YOUR_INFURA_PROJECT_ID'
})
    .then(maker => { window.maker = maker })
    .then(() => maker.authenticate())
  .then(() => maker.openCdp())
  .then(cdp => console.log(cdp.id));
</script>
```

## **Quick Example**

Using the [Maker](https://makerdao.com/documentation/#maker) and [CDP](https://makerdao.com/documentation/#cdp) APIs, the code shown on the right opens a cdp, locks 0.25 ETH into it, draws out 50 Dai, and then logs information about the newly opened position to the console.

```js
import Maker from '@makerdao/dai';
    
async function openLockDraw() {
    const maker = await Maker.create("http", {
        privateKey: YOUR_PRIVATE_KEY,
        url: 'https://kovan.infura.io/v3/YOUR_INFURA_PROJECT_ID'
    });

  await maker.authenticate();
  const cdp = await maker.openCdp();

  await cdp.lockEth(0.25);
  await cdp.drawDai(50);

  const debt = await cdp.getDebtValue();
  console.log(debt.toString); // '50.00 DAI'
}

openLockDraw();
```