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

- Go to your data directory. Defaults to `<app-dir>/data`, unless you put something else in `DDIR` flag at start
- `mkdir -p config/static.json`
- Copy the above config and change it as you want
- `mount` serve as common mount point of all your public folders
- `disabled` to temporary disable some of available **mount points**

