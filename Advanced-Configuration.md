# Overriding contract addresses

To be able to override the address of one of the contracts bundled with Dai.js, you can pass the `smartContract.addressOverrides` option.

```js
const service = Maker.create('test' {
  smartContract: {
    addressOverrides: {
      PROXY_REGISTRY: '0xYourAddress'
    }
  } 
});
```
