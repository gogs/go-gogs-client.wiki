# Overview

This is a set of documents which describes Gogs API usage, since it's still in early stage:

1. Content of documentation and APIs are subject to change.
2. We do not provide documentation in other languages.
3. Aim to be format similar to [GitHub v3 APIs](https://developer.github.com/v3/).

### Implementation Status

The following list syncs with `develop` branch of Gogs (`[-]` means planned but feature itself has not been implemented yet in Gogs).

- [x] Activity
    - [ ] Feeds
    - [-] Notifications
    - [ ] Starring
    - [ ] Watching
- [-] Gists
- [ ] Git Data
    - [ ] Blobs
    - [ ] Commits
    - [ ] References
    - [ ] Tags
    - [ ] Trees
- [ ] Issues
    - [ ] Assignees
    - [ ] Comments
    - [x] Labels
    - [x] Milestones
- [x] Miscellaneous
    - [ ] Gitignore
    - [x] Markdown
- [x] Organizations
    - [ ] Members
    - [ ] Teams
    - [ ] Webhooks
- [ ] Pull Requests
    - [-] Review Comments
- [ ] Repositories
    - [ ] Collaborators
    - [-] Comments
    - [ ] Commits
    - [x] Contents
    - [x] Deploy Keys
    - [ ] Forks
    - [ ] Releases
    - [ ] Webhooks
- [x] Users
    - [x] Emails
    - [x] Followers
    - [x] Public Keys
- [x] Administration
    - [-] Stats
    - [x] Users
    - [ ] Organizations
    - [ ] Repositories
    - [ ] Authentications
    - [-] Configuration
    - [ ] Notices

If you have any questions or concern, please [file an issue](https://github.com/gogits/go-gogs-client/issues/new). :blush:

### Installation 

The API is preinstalled with the base Gogs deployment. See [current version](https://github.com/gogits/go-gogs-client/wiki/Home/_edit#current-version) and [api source](https://github.com/gogits/gogs/tree/master/routes/api) for more details.

### Current Version

All Gogs APIs are under **v1** using request path prefix `/api/v1`.

### Parameters

Parameters of all requests use POST method can be passed through a normal HTML form or JSON data, but sending JSON is recommended.

### Authentication

There are three ways to authenticate through Gogs API v1. Requests that require authentication will return `404 Not Found`, instead of `403 Forbidden`, in some places. This is to prevent the accidental leakage of private repositories to unauthorized users.

#### Basic Authentication

```shell
$ curl -u "unknwon" https://try.gogs.io/api/v1/users/unknwon/tokens
```

Basic authentication can be used for all Gogs APIs.

#### Access Token

Personal access tokens are easier to manage and use, but except for few APIs(e.g. API to generate or get a access token), and they can be sent in **header** or **URL query**.

```shell
$ curl -H "Authorization: token ACCESS-TOKEN" https://try.gogs.io/api/v1/user/repos
$ curl https://try.gogs.io/api/v1/user/repos?token=ACCESS-TOKEN
```

#### Other Implementations

- [Android](https://github.com/unfoldingWord-dev/android-gogs-client)

### Notes

- The style of documentation is heavily influenced by [GitHub Developer](https://developer.github.com/).