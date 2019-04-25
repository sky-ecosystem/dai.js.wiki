## Summary


### Eth2Dai Direct Plugin

This plugin can be injected into [dai.js](https://github.com/makerdao/dai.js) to execute atomic trades on [Eth2Dai](https://eth2dai.com/). It uses the contract FKA [Oasis Direct Proxy](https://github.com/makerdao/oasis-direct-proxy) to interact with the underlying [Maker OTC](https://github.com/makerdao/maker-otc) contract.

### Getting Started 

**Installation**

```
$ git clone https://github.com/makerdao/dai-plugin-eth2dai-direct.git
$ cd dai-plugin-eth2dai-direct/
$ yarn
$ git submodule update --init --recursive
```

* Run tests with `yarn test`
* Run testnet with `yarn test:net`. This will run by default with `yarn test`, but can also run independently
* Build for publication with `yarn build`



## Basic Usage

To configure the [SDK](https://www.npmjs.com/package/@makerdao/dai) with this plugin:
```
$ yarn add @makerdao/dai
$ yarn add @makerdao/dai-plugin-eth2dai-direct
```
```js
import Maker from '@makerdao/dai';
import Eth2DaiDirect from '@makerdao/dai-plugin-eth2dai-direct';

async function createMakerAndSellEth(amount) {
  const maker = await Maker.create('browser', {
    plugins: [Eth2DaiDirect]
  });
  await maker.authenticate();
  await maker.service('exchange').sell('ETH', 'DAI', amount);
}
```

**Note** that the `'browser'` preset above is only an example, not a specific requirement of the Eth2Dai Direct plugin. For more information about available presets, configuration options, and additional plugins, check the [dai.js docs](https://github.com/makerdao/dai.js/wiki).