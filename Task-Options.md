Extracted from [boot_reload.clj#L99](https://github.com/adzerk-oss/boot-reload/blob/master/src/adzerk/boot_reload.clj#L99)


short | long               | name      | type      | description
---   | ---                | ---       | ---       | ---
`b`   | `ids`              | BUILD_IDS | `#{str}`  | Only inject reloading into these builds (= .cljs.edn files)
`i`   | `ip`               | ADDR      | `str`     | The IP address for the websocket server to listen on. (optional)
`p`   | `port`             | PORT      | `int`     | The port the websocket server listens on. (optional)
`_`   | `ws-port`          | PORT      | `int`     | The port the websocket will connect to. (optional)
`w`   | `ws-host`          | WSADDR    | `str`     | The websocket host clients connect to. Defaults to current host. (optional)
`s`   | `secure`           |           | `bool`    | Flag to indicate whether the client should connect via wss. Defaults to false.
`j`   | `on-jsload`        | SYM       | `sym`     | The callback to call when JS files are reloaded. (optional)
`_`   | `asset-host`       | HOST      | `str`     | The asset-host where to load files from. Defaults to host of opened page. (optional)
`a`   | `asset-path`       | PATH      | `str`     | Sets the output directory for temporary files used during compilation. (optional)
`c`   | `cljs-asset-path`  | PATH      | `str`     | The actual asset path. This is added to the start of reloaded urls. (optional)
`o`   | `open-file`        | COMMAND   | `str`     | The command to run when warning or exception is clicked on HUD. Passed to format. (optional)
`v`   | `disable-hud`      |           | `bool`    | Toggle to disable HUD. Defaults to false (visible).
`t`   | `target-path`      |      VAL  | `str`     | Target path to load files from, used WHEN serving files using file: protocol. (optional)
`_`   | `only-by-re`       | REGEXES   | `[regex]` | Vector of path regexes (for `boot.core/by-re`) to restrict reloads to only files within these paths (optional).
