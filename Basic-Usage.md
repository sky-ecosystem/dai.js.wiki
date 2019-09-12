## Summary

This section details the basic process of getting a Dai.js plugin up and running. A benefit of the Dai.js library is that it allows anyone to take advantage of the pluggable architecture. It’s important to note that the use of plugins can depend on other services through a built-in dependency injection framework but can also be configured through the Maker config file/config options.

**Prerequisite/Notes:** 

- You can build a plugin as a separate npm package or as logic within your app. This particular example assumes that you are using it as an npm package. For an example of how to use it within your app, visit [this](https://github.com/ethanbennett/dai-react-template) Github repository. Additionally, for a great video explanation, see this talk on ["Out-of-the-box UX Upgrades: Dai.js and DSProxy"](https://www.youtube.com/watch?v=ww9BC3V6dCU).
- If you want to build your own plugin, you will need to inherit a service class from the services-core library. In this example, we use the LocalService as the default.

## Getting Started

In order to configure the SDK with one of the [dai.js plugins](https://github.com/makerdao/dai.js/wiki/Links-to-available-plugins) you must first run the following:

```js
$ yarn add @makerdao/dai
$ yarn add @makerdao/<plugin repo's name>
```

The next step is to import the appropriate repositories. Note that when using a dai plugin, you will need to always import `@makerdao/dai`. The reason for this is to inject your plugin to your instance of the SDK. However, the plugin repo will vary.

```js
import Maker from '@makerdao/dai';
import < Plugin Name > from '@<location of plugin>';

```

## Basic General Documentation about the plugins key

If you have any application-specific contracts to add, you can add it into the configuration as well.

### Example:

**Adding Contracts and Settings**

- Contract address and ABI (in this case, for the OTC proxy contract)
- Config
    - Add the arbitrary settings
    - Additional services
    - Refer to the rest of the documentation [here](https://github.com/makerdao/dai.js/wiki/Maker#options) for other options to add to your settings.
```js
        import Maker from '@makerdao/dai';
        import BuyDaiService from './services/BuyDaiService';
        import addresses from './contracts/addresses';
        import otcProxyAbi from './contracts/abis/otcProxy.json';
        
        const contracts = {
          ['OTC_PROXY']: {
            address: addresses.OTC_PROXY,
            abi: otcProxyAbi
          }
        }
        
        const config = {
          addConfig: function(config) {
            return {
              ...config,
              additionalServices: ['buyDai'],
              buyDai: [BuyDaiService],
              smartContract: {
                addContracts: contracts
              }
            }
          }
        }
```
[Source code](https://github.com/ethanbennett/dai-react-template/blob/ethdenver/src/eth/maker.js)

## Example (Eth2Dai):

The Eth2Dai plugin can be injected into [dai.js](https://github.com/makerdao/dai.js) to execute atomic trades on [Eth2Dai](https://eth2dai.com/). It uses the contract [Oasis Direct Proxy](https://github.com/makerdao/oasis-direct-proxy) to interact with the underlying [Maker OTC](https://github.com/makerdao/maker-otc) contract. The below snippet shows you how to configure the [SDK](https://www.npmjs.com/package/@makerdao/dai) with the Eth2Dai plugin by showing how it is imported and consumed:
```js
    $ yarn add @makerdao/dai
    $ yarn add @makerdao/dai-plugin-eth2dai-instant
    $ yarn add @makerdao/services-core
```

```js
    import Maker from '@makerdao/dai';
    import Eth2DaiInstant from '@makerdao/dai-plugin-eth2dai-instant';
    import {LocalService} from '@makerdao/services-core'; 
    
    export default class SellEth extends LocalService {
      constructor(name = 'sellEth') {
        super(name, []);
      }
    
      async function createMakerAndSellEth(amount) {
        const maker = await Maker.create('browser', {
          plugins: [Eth2DaiInstant]
        });
        await maker.authenticate();
        await maker.service('exchange').sell('ETH', 'DAI', amount);
      }
```

**Note:** 
The 'browser' preset above is only an example, it is not a specific requirement of the Eth2Dai Instant plugin. For the full example, please visit the Eth2Dai Instant Plugin [README](https://github.com/makerdao/dai-plugin-eth2dai-instant/blob/master/README.md).

