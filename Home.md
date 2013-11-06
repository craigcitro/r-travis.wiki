# Configuration Options

## OSX

To build on OSX, change the first line of your `.travis.yml` to:

    language: objective-c

Note that it's not currently possible to have *one* branch that runs tests on both Linux and OSX.

## Build and test options

Options used for building or testing your R package can be controlled by uncommenting one or both of the following; the values here are the defaults, which live in [`travis-tool.sh`](https://github.com/craigcitro/r-travis/blob/master/scripts/travis-tool.sh#L8):

     env:
       global:
         - CRAN: http://cran.rstudio.com
         - R_BUILD_ARGS="--no-build-vignettes --no-manual"
         - R_CHECK_ARGS="--no-build-vignettes --no-manual --as-cran"
         - BOOTSTRAP_LATEX=""

See the [travis docs](http://about.travis-ci.org/docs/user/build-configuration/#The-Build-Matrix) for more information.

## Logs

To only dump logs on failure by using `after_failure` instead of `after_script`.

    after_script:
      - ./travis-tool.sh dump_logs

## Selective testing of branches

To restrict the branches to test, see the [travis docs](http://about.travis-ci.org/docs/user/build-configuration/#Specify-branches-to-build). For instance, to tests all branches except those with suffix `-expt` ("experimental"), use

     branches:
       except:
         - /-expt$/

Note that in general it is advisable to test (almost) all branches in order to automatically test pending pull requests.


# Recipes