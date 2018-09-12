What if you want to make certain folders inside your app as public folders too? Of course you can copy those to the default public folder (`<app-dir>/cuks/static/public`). But that isn't pretty. And uncool.

The smart way doing this is by using what it called resource file.

Basically, resource file is just a configuration file with the keys as mount points and its values is the directory you want to make it public. Example:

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

You can put these as values:

- Path relative to app directory
- Absolute path
- `adir:` translated as path relative to the app directory
- `ddir:` translated as path relative to the data directory
- `pdir:` translated as path relative to the root of your package directory (use ONLY if you write a CUK package)

