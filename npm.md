```toml
 [[command]]
    name            = "npm"
    image           = "node:20"
    entrypoint      = "npm"
    removeContainer = true
    impersonate     = true
    addGroups       = true
    workDir         = "${PWD}"
    isInteractive   = true
    requireEnvVars  = true
    envvars         = [
      "PWD=${PWD}",
      "HOME=${HOME}"
    ]
    volumes         = [
        "${PWD}:${PWD}",
        "${HOME}:${HOME}"
    ]
```