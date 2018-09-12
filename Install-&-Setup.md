To install this package, invoke this command inside your Rappopo CUK app directory:

```
$ npm install --save @rappopo/cuk-static
```

By default, the following configuration apply:

```
{ 
  "common": {
    "mount": "/assets",
    "disabled": []
  }
}
```

To change it to suite your app, do these:

- Go to your data directory. Default to `<app-dir>/data`, unless you put something else in `DDIR` environment variable at start
- `mkdir -p config/static.json`
- Copy the above config and change it to suite your need
- `mount` serve as common mount point of all your public folders
- `disabled` to temporary disable some of available mount points. E.g: `/assets/images` will disable all static urls start with `/assets/images`


