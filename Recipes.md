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

## `XML`

```yml
install:
  - ./travis-tool.sh aptget install r-cran-xml 
```
See https://github.com/csgillespie/travis-examples/tree/travis-xml

## Multiple packages in a single repository

 * See https://github.com/csgillespie/travis-examples/tree/multiple-packages