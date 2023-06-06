```toml
 [[command]]
    name            = "npm"
    image           = "node:20"
    removeContainer = true
    entrypoint="npm"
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