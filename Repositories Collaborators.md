# Repositories Collaborators

## Add user as a collaborator

```
PUT /repos/:username/:reponame/collaborators/:collaborator
```

##### Parameters

|Name|Type|Description|
|----|----|-----------|
|permission|string|The permission to grant the collaborator. Can be one of `read`, `write` and `admin`. Default is `write`. Read details on [forum](https://discuss.gogs.io/t/how-to-manage-collaborators/87)|