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
