Upload `my.jar` using the deploy key `xxxxx` to channel `8E5D8104-7A61-4230-9194-5E639F01B089`

```
curl -X PUT --data @my.jar https://deploy:xxxxx@thedrone.packagedrone.org/api/v1/upload/channel/8E5D8104-7A61-4230-9194-5E639F01B089/my.jar
```

Add the provided parameter `test:foo` with value `var`:

```
curl -X PUT --data @my.jar https://deploy:xxxxx@thedrone.packagedrone.org/api/v1/upload/channel/8E5D8104-7A61-4230-9194-5E639F01B089?test:foo=bar
```