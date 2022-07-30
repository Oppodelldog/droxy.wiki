Execute docker php inside WSL

    [[command]]
     name="php8"
     image="php:8.0"
     entryPoint="php"
     removeContainer=true
     impersonate=true
     volumes=[
        "${PWD}:${PWD}",
        "${PWD}/php/testproject:/opt/project"
     ]