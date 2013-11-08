## `rJava`

```yml
language: java
install:
  - sudo R CMD javareconf
```

## `RODBC`

```yml
install:
  - ./travis-tool.sh aptget_install unixodbc-dev
```
## Multiple packages in a single repository

 * See https://github.com/csgillespie/travis-examples/tree/multiple-packages