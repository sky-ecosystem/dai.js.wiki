**NOTE** Still in beta, view the PR [here](https://github.com/makerdao/dai.js/pull/200)

The `multicall` service is used to aggregate multiple smart-contract calls into a more user-friendly, run-time constructed API which can be easily consumed by frontend applications. The service leverages the [Multicall.js](https://github.com/makerdao/multicall.js) and [RxJS](https://rxjs-dev.firebaseapp.com/) libraries to provide live reactive data with minimal polling overhead that is necessary to visualise the state of blockchain dapps.

### Starting the watcher
To begin, call `multicallService.start()`. This initialises the watcher and will do an initial data fetch on any registered calls already defined.

## Constructing the framework

The multicall service requires the specification of `schemas` which are divided into two types of javascript objects, `base` and `computed`. Both schema types produce what are known as `observables` which are a product of the `RxJS` library. 

### RxJS
An RxJS observable is best described as a representation of a set of values over time. To express this data set, we can call  `.subscribe()` on the observable object and define actions which are reactive on the basis of some future value.

In the context of the multicall service, a `base` or `computed` observable is the set of values for a function call in a smart-contract across time. These observables can then be subscribed to in our frontends, enabling the observation of contract data in real-time without having to fetch the data manually. 

Observables can also be created through the composition of other observables. This means we can define some operation, the product of two observables and be able to subscribe to it. An example would be having two observables A and B which produce numerical values which change across time. An observable C can be created which will always produce the outcome of A * B at any point in time.

### Base schema
A base schema specifies a contract call. This schema requires the 

- name of the contract as specified in the dai.js configuration
- name of the function call
- arguments for that function call if required
- label for the observable

As an example, to construct the schema to get the number of vaults that exist, we must call the [cdpManager contract](https://github.com/makerdao/dss-cdp-manager/blob/master/src/DssCdpManager.sol#L24) which is keyed as `CDP_MANAGER` in the [addresses](https://github.com/makerdao/dai.js/blob/dev/packages/dai-plugin-mcd/contracts/addresses/mainnet.json) file. 

The function we must call is `cdpi()(uint256)`. It is important to recognise the ordering and structure of these brackets. The first set of brackets will contain a sequence of types as arguments to the function. As there are none, in this case, there is no expected argument. The second set of brackets specifies the return value(s) which in this case, we are expecting back a numerical value.

```javascript
// Observable name
const VAULTS_CREATED = 'vaultsCreated`

const cdpManagerCdpi = {                  // schema name
  generate: () => ({                                 // generate function
    id: 'CDP_MANAGER.cdpi',                // schema id
    contractName: 'CDP_MANAGER',   // schema contract
    call: ['cdpi()(uint256)']                     // schema call array
  }),
  returns: [[VAULTS_CREATED]]         // returns array
};
```

**Observable Name** - The observable name should be clear and concise. It should not conflict with any other observable name also specified. As the contract function `cdpi()` is not indicative of what it's return value is meant to be it is good practice to name the observable to something which is. The cdpi() function is a count which increments on each newly created vault, thereby the 'vaultsCreated' name should be sufficient. 

**Schema Name** -  Naming the base schema object can be anything but one convention to use is camel casing and concatenating the contract name and function to be called.

**Generate function** - As should be clear from the code example, the generate function produces an object. The purpose of using a function is for more flexible schema generation which we will see in further examples. 

**Schema Id** - The id is used by the multicall service to identify subscriptions to the multicall watcher. It should be unique in the context of how unique the call is. This means that if we have a call to map function, e.g [vat.ilks](https://github.com/makerdao/dss/blob/master/src/vat.sol), the id would be in that case `vat.ilks.<ilkName>` as there may be multiple multiple calls for multiple ilks.

**Contract Name** - This should reflect the name of the contract as specified in the configured addresses. The service will retrieve the contract address from the smart-contract service which enables address lookup based on contract name.

**Schema Call array** - There's a specific structure for the call array. The first index must be a string value containing the contract call. Subsequent items in the array would be call parameters and should be specified in relation to the first set of brackets. As there are no parameters needed for this call, the array only contains the call string.

**Returns array** - This is an array of tuples which define the observable API call in the first index of the tuple array. The second item in the tuple is a callback function which is applied to the returned value.

```javascript
const VAULT_TYPE = 'vaultType'
const cdpManagerIlks = {
  generate: id => ({
    id: `CDP_MANAGER.ilks(${id})`,
    contractName: 'CDP_MANAGER',
    call: ['ilks(uint256)(bytes32)', parseInt(id)]
  }),
  returns: [[VAULT_TYPE, bytesToString]]
};
```

The above is a more complex example of how a base schema would be generated for a contract call with arguments. The function call specifies a vault id as an argument. We can see how the call takes an integer as an argument in the call array, relating to the `uint256` argument defined in the call string. We also see how it returns a bytes32 which is converted to a human-readable string in the returns tuple using the `bytesToString()` function. 

```javascript
export const vatIlks = {
  generate: ilkName => ({
    id: `MCD_VAT.ilks(${ilkName})`,
    contractName: 'MCD_VAT',
    call: [
      'ilks(bytes32)(uint256,uint256,uint256,uint256,uint256)',
      toHex(ilkName)
    ]
  }),
  returns: [
    [TOTAL_ENCUMBERED_DEBT, BigNumber],
    [DEBT_SCALING_FACTOR, fromRay],
    [PRICE_WITH_SAFETY_MARGIN, fromRay],
    [DEBT_CEILING, v => MDAI(v, 'rad')],
    [DEBT_FLOOR, fromRad]
  ]
};
```

This above schema example illustrates how several base observables are generated from a single contract call. For each return value specified in the call string, there is a corresponding observable key and callback pair specified in the returns array.

### registerSchema()

Before any calls can be made, the service must first register these schemas. This is done using the `registerSchema()` function which takes either an array of schemas or an object mapping of schemas.

```javascript
multicallService.registerSchemas([cdpManagerCdpi, cdpManagerIlks, vatIlks]);
```

### watchObservable()

Once registered, we are now able to query the service for the observable API using the `watchObservable()` function. It follows a very simple pattern where the first argument is the observable key, the subsequent arguments are the arguments to the contract call as specified by the schema's `generate()` function.

What is returned is an observable object which can then be subscribed to as explained in the RxJS section.

```javascript
multicallService.watchObservable('vaultsCreated')
                          .subscribe(value => console.log("Total Vaults:", value));

// Prints each time a new vault is created
Total Vaults: 1,
Total Vaults: 2,
Total Vaults: 3,
...

const vaultId = 1;
const vaultType$ = multicallService.watchObservable('vaultType', vaultId); // $ on a variable name indicates that it is an observable

vaultType$.subscribe(v => console.log(v)); // => "ETH-A"
vaultType$.unsubscribe(); // no longer make requests
```

The multicall service also provides a useful function `latest()` which returns a promise on the next observed value. This comes in handy for some calls which we don't expect to change over time. `'vaultType'` is one of these values as a vault cannot change its underlying collateral-type. 

```javascript
console.log(await multicallService.latest('vaultType', vaultId); // => "ETH-A"
```

### Computed Schema

The utility of creating observables for all smart-contract data endpoints is useful as it very easily allows us to observe the state of the entire system. The downside having only base observables is that some smart-contract calls are dependent on the output from other smart-contract calls. 

For instance, the maker protocol requires a user to use a proxy contract in order to use the functions of the system. In order to call some of these functions with base observables, we would first have to call the proxy contract to get the users proxy address first and then make the calls we want to make. 

This requires a lot of "wiring together"  of different function calls and subscriptions and would be far more trouble than it's probably worth if we were to do this on the frontend. To get around this, we can create a `computed` schema, to internalise this "wiring" of calls by composing separate base observables together and defining what to do with their outputs. 

This is even more useful for a second reason as many call endpoints in smart-contract systems produce results which are only factors of abstract values which are only realised when some function is applied to them. The example in the maker protocol for this is how debt for a  vault is calculated, as the product of the `debt-scaling-factor` (`rate`) and it's `encumbered debt` (`art`). Computed schemas allow for these relationships to be described and once registered through the service like the `base` schemas, produce an API call no different to the `base` calls.

Starting simply, below are two base schemas which we will use to create a computed schema. 

```javascript
const PROXY_ADDRESS = 'proxyAddress';
const proxyRegistryProxies = {
  generate: address => ({
    id: `PROXY_REGISTRY.proxies(${address})`,
    contractName: 'PROXY_REGISTRY',
    call: ['proxies(address)(address)', address]
  }),
  returns: [[PROXY_ADDRESS]]
};

export const potpie = {
  generate: proxyAddress => ({
    id: `MCD_POT.pie(${proxyAddress})`,
    contractName: 'MCD_POT',
    call: ['pie(address)(uint256)', proxyAddress]
  }),
  returns: [[SAVINGS_DAI, fromWei]]
};
```

`proxyRegistryProxies` will produce a base observable which will return the proxy address for a users address. `potpie` will take a proxy address that returns the amount of savings the user has in the pot contract. Connecting these together as a computed schema looks like so:

```javascript
const SAVINGS_DAI_BY_ADDRESS = 'savingsDaiByAddress';
const savingsDaiByAddress = {
  generate: address => ({
    dependencies: [[SAVINGS_DAI, [PROXY_ADDRESS, address]]],
    computed: v => v
  })
};
```
There are a number of differences in comparison to the base schema shown earlier. The name of the schema, `savingsDaiByAddress` will become the observable key, unlike the base schema where they are defined in the returns array. The generate function is the same as before and the args specified in this function become the expected arguments in the API call which would be:

```javascript
multicallService.watchObservable('savingsDaiByAddress', '0xDEAD...BEEF');
```
The generate function must return an object specifying two values keyed by `dependencies` and `computed` respectively. The dependency function can either return an array as shown above or a function which will return an array. We will see the function example later on. 

The dependency array is two-dimensional. If we look at the outer array, it lists a series of "call entries". Each call entry will return an argument in the computed function. In this instance, there is only one call entry and therefore only one returned argument for the computed function. As we will see later on, more call entries result in more computed function arguments.

The call entry is itself an array which must have at its 0th index an observable key, `base` or `computed`. That observable key may expect some arguments to be called with and they can be placed in the subsequent indexes of the array in the order outlined by the schema for that observable key. 

Where we wish to use a "dependent observable" as an argument or in conjunction with other arguments, we do so by creating another call entry array which should have the key for the "dependent observable" and it's arguments outlined the same as the first. This nesting of call entries creates a "dependency tree" of multiple call points that exponentially grows as the complexity of the call increases. How we manage to do this in the service is by recursively calling the "child" nodes of the tree first and "piping" the resulting values for those calls into the parent nodes. This process repeats until the root node is reached and the desired value is produced.

In the context of the example, the `PROXY_ADDRESS` schema is recognised as a dependency of `SAVINGS_DAI` and evaluated first producing an observable which returns an address. When an address is produced, the `SAVINGS_DAI` observable will take the address as an argument in its call giving us the expected value.

Extending this further to calculate the user's dai balance locked into the DSR, we must compute the product of the user's balance defined in the Pot contract, `savingsDai` as shown above, (`pot`), and the `savingsRateAccumulator`, (`chi`). It looks like:

```javascript
const daiLockedInDsr = {
  generate: address => ({
    dependencies: [
      [SAVINGS_DAI, [PROXY_ADDRESS, address]],
      [SAVINGS_RATE_ACCUMULATOR]
    ],
    computed: (savingsDai, savingsRateAccumulator) => {
      return savingsDai.times(savingsRateAccumulator);
    }
  })
};
```

In this example, we can see that the dependency array consists of two entries corresponding with two results in the computed function. Similar to before, we are doing the wiring behind the scenes to retrieve the users proxy address and using the result to retrieve the user's savings balance while also fetching the savingsRateAccumulator. The resulting observable will then return a value corresponding to the result of the computed function for the two values.

```javascript
multicallService.watchObservable('daiLockedInDsr`, '0xDEAD...BEEF');
```

This last example shows how we can use the internal dai.js service architecture to access information in the schema to specify an even simpler API call. Essentially we can remove the requirement to pass the user's address in the generate function and fetch it internally by binding the multicall service's `get` function into the value referenced by the dependency key if that value is a function.

```javascript
export const daiLockedInDsr = {
  generate: () => ({
    dependencies: ({ get }) => [
      [SAVINGS_DAI, [PROXY_ADDRESS, get('web3').currentAddress()]],
      [SAVINGS_RATE_ACCUMULATOR]
    ],
    computed: (savingsDai, savingsRateAccumulator) => {
      return savingsDai.times(savingsRateAccumulator));
    }
  })
};
```

As is shown, we can use the `get()` to find the `web3` service and get the current connected address. This results in us only having to make the API call for `daiLockedInDsr` like:

```javascript
multicallService.watchObservable('daiLockedInDsr');
```
