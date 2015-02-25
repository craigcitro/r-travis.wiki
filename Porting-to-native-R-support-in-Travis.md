Now that R is [natively supported on Travis](http://blog.travis-ci.com/2015-02-26-test-your-r-applications-on-travis-ci/), most users are encouraged to switch.

The [official documentation on R support in Travis](http://docs.travis-ci.com/user/languages/r/) lists all the options.

## Simple configuration

If you've been using the sample config, your new `.travis.yml` is pretty simple:

    language: r

You can add extra options (email notification, etc), but the defaults will work for you if you don't need any additional packages installed beyond your package dependencies.

## More complex configuration

The configuration for R builds in Travis is a bit different than this repo: it's a *declarative* approach, as opposed to the more *imperative* approach we use with `travis-tool.sh`. This means that instead of specifying a list of commands to run in a fixed order, you list your dependencies, and the system takes care of the rest. (Under the hood, it's mostly similar code -- we just use it differently.)

Here's a quick conversion guide for the commonly used install commands:

<table>
 <tbody>
  <tr>
   <th><code>r-travis</code></th>
   <th>native support</th>
  </tr>
  <tr>
   <td><code>- ./travis-tool.sh aptget_install pkg1 pkg2</code></td>
   <td><pre>
apt_packages:
 - pkg1
 - pkg2</pre></td>
  </tr>
  <tr>
   <td>(unsupported)</td>
   <td><pre>
brew_packages:
 - pkg1
 - pkg2</pre></td>
  </tr>
  <tr>
   <td><code>- ./travis-tool.sh r_binary_install pkg1 pkg2</code></td>
   <td><pre>
r_binary_packages:
 - pkg1
 - pkg2</pre></td>
  </tr>
  <tr>
   <td><code>- ./travis-tool.sh r_install pkg1 pkg2</code></td>
   <td><pre>
r_packages:
 - pkg1
 - pkg2</pre></td>
  </tr>
  <tr>
   <td><code>- ./travis-tool.sh bioc_install pkg1 pkg2</code></td>
   <td><pre>
bioc_packages:
 - pkg1
 - pkg2</pre></td>
  </tr>
  <tr>
   <td><code>- ./travis-tool.sh github_install user/repo1 user/repo2</code></td>
   <td><pre>
r_github_packages:
 - user/repo1
 - user/repo2</pre></td>
  </tr>
 </tbody>
</table>

Note that the order listed here is the order these lists are processed on Travis -- so each list can depend on packages in the list before it already being installed.

With native support, we also simplify things by always installing `LaTeX` and `pandoc`, and building vignettes as part of the package check. This makes configuration easier, and these dependencies will (hopefully) be pushed into a base image soon.