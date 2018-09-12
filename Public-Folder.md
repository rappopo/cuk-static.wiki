Public folder is THE folder that is open to public. All files in it are immediately accessible for read and download.

Public folder can be accessed using this url:

> `http://<domain>[:port]/<mount-point>/<path/subpath/your.file>`

By default, `mount-point` is set to `assets`. If you want to change it to something else, do these steps:

- Go to your data directory. Usually it is `<app-dir>/data`
- `mkdir -p config/static.json`
- Add or edit property `mount`:
- ```js
  { 
    "common": {
      "mount": "/<new-mount-point>"
    }
  }
  ```
- Restart CUK

