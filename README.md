# skills (moved)

The CoffeeJSON agent skills live in
[coffeejson](https://github.com/coffeejson-org/coffeejson/tree/main/plugins/coffeejson),
beside the format they describe.

```sh
npx skills add coffeejson-org/coffeejson
```

```
/plugin marketplace add coffeejson-org/coffeejson
/plugin install coffeejson@coffeejson
```

Installed the plugin from here? `claude plugin marketplace update coffeejson`
then `claude plugin update coffeejson@coffeejson` moves it on. To install from
the new home directly, run `/plugin marketplace remove coffeejson` first.

Installed a skill with `npx skills` from here? Run the install line above again;
it replaces the lock entry.

## License

[Apache-2.0](LICENSE). The format it describes is public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
