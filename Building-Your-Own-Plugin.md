## Summary

Use the Dai Plugin Template to build your own plugin. 

### Getting Started

The firs step to create your own plugin is to fork [this](https://github.com/makerdao/dai-plugin-template) repository and replace the sample code with your own code. Check `src/SampleService.js` and `src/index.js` for examples of how to structure your services and configuration.

### Installation

```
$ yarn
$ git submodule update --init --recursive
```

* `yarn test:net` will launch a ganache testchain with all relevant Maker contracts deployed. Additional contracts would need to be added manually to the scripts in the testchain submodule, but it would be cool to have a script for injecting them at some point.

* Add tests with the suffix `*.spec.js` in the `test` directory and run them with `yarn test`.

* Build the code for production with `yarn build`.