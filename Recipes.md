### Worked examples 

The following examples are found in the [travis-examples](https://raw.github.com/csgillespie/travis-examples/) repository.

 * [Basic set-up](https://github.com/csgillespie/travis-examples/tree/travis-basic)
 * Package not in the [root directory](https://github.com/csgillespie/travis-examples/tree/travis-basic-directory)
 * Package that contains a [vignette](https://github.com/csgillespie/travis-examples/tree/travis-vignette)
 * [Multiple packages](https://github.com/csgillespie/travis-examples/tree/multiple-packages) in a single repository
 * [XML dependency](https://github.com/csgillespie/travis-examples/tree/travis-xml)
 * [rJava dependency](https://github.com/csgillespie/travis-examples/tree/travis-rjava)
 * [RODBC dependency](https://github.com/csgillespie/travis-examples/tree/travis-RODBC)
 * [Bioconductor example](https://github.com/csgillespie/travis-examples/tree/travis-bioconductor)
 * [Compiling](https://github.com/csgillespie/travis-examples/tree/travis-knitr) (only) knitr documents, i.e. you are not building a package.

 

### Tests that require a working X server

Start a virtual framebuffer:

```
env:
  global:
    - DISPLAY=:99.0
install:
  - sh -e /etc/init.d/xvfb start
```

Alternatively, install the `xvfb-run` package and prefix the call with `xvfb-run` as shown in [this StackOverflow questions](http://stackoverflow.com/questions/1710853/how-to-run-r-on-a-server-without-x11-and-avoid-broken-dependencies/)

### Upload files to your Dropbox account

First you need the `dropbox.sh` script. Add these lines in your `before_install`

```yml
- curl -OL http://raw.github.com/romainfrancois/r-travis/master/scripts/dropbox.sh
- chmod 755 ./dropbox.sh
```

The use the script anywhere to upload files to your dropbox, for example: 

```yml
after_script:
  - ./dropbox.sh upload mypackage.Rcheck/00check.log
```

You need proper authorization to upload files to dropbox, so you need to set these environment variables: 

```yml
APPKEY=xxx
APPSECRET=yyy
ACCESS_LEVEL=sandbox
OAUTH_ACCESS_TOKEN=xxx
OAUTH_ACCESS_TOKEN_SECRET=xxx
```

The first thing to do is [create a dropbox app](https://www.dropbox.com/developers/apps/create). This gives you `APPKEY` and `APPSECRET`. You can then get oauth tokens: 

```sh
# replace by yours
export APPKEY="-----"
export APPSECRET="------"

curl -k -s --show-error --globoff -i --data "oauth_consumer_key=$APPKEY&oauth_signature_method=PLAINTEXT&oauth_signature=$APPSECRET%26" "https://api.dropbox.com/1/oauth/request_token" | tail -n1
```

This should give you something that looks like this: 

```
oauth_token_secret=xxxxx&oauth_token=xxxxx
```

Next, we need to use travis to encrypt these keys as we do not want to make them publicly available. See [this](http://about.travis-ci.org/docs/user/encryption-keys/) for details. 

Run this in your repo directory

```
travis encrypt APPKEY=xxx --add
```

This will add a line in your `.travis.yml` that encrypts the variable. Do the same for `APPSECRET`, `OAUTH_ACCESS_TOKEN` and `OAUTH_ACCESS_TOKEN_SECRET`. 