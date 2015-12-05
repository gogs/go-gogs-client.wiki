# Administration Users

## Create a public key for user

```
POST /admin/users/:username/keys
```

##### Parameters

|Name|Type|Description|
|----|----|-----------|
|title|string|**Required** The name of the key|
|key|string|**Required** The content of the key|
