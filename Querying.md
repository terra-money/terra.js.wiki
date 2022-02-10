Once connected to the blockchain via an `LCDClient` instance, you can begin querying data from it. Data access is organized into various module APIs, which are accessible from within the `LCDClient` instance. Because they make HTTP requests in the background, they are Promises that can be awaited in order to not block during network IO.

```ts
async main() {
  const marketParams = await terra.market.parameters();
  const exchangeRates = await terra.oracle.exchangeRates();
  console.log(marketParams.base_pool);
  console.log(exchangeRates.get('uusd'));
}

main();
```

Consult https://docs.terra.money/docs/develop/sdks/terra-js/README.html for an overview of modules available on the `terra` `LCDClient` instance.