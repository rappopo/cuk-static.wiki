What if you want to make certain folders inside your app as public folders too? Of course you can copy those to the default public folder (`<app-dir>/cuks/static/public`). But that isn't pretty. And uncool.

The smart way doing this is by using what I called resource file.

Basically, resource file is just a json file with the keys as mount points and its values is the directory you want to make it public. Example:

```js
{
  "/jquery": "./node_modules/jquery/dist",
  "/scripts": "adir:/myscripts",
  ...
}
```

Those will be mounted like the following:

```
<app-dir>/node_modules/jquery/dist/* => http://<domain>:<port>/assets/jquery/*
<app-dir>/myscripts/*                => http://<domain>:<port>/assets/scripts/*
```

You can put as values:

- Path relative to app directory
- Absolute path
- `adir:` translated as path relative to app directory
- `ddir:` translated as path relative to data directory
- `pdir:` translated as path relative to current package directory (only use inside a CUK package)

