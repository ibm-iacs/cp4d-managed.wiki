Welcome to the cp4d-managed wiki!

Reference : https://gatsby-theme-carbon.vercel.app/getting-started

## Setup
### STEP 1
`npx gatsby new cp4d-managed  https://github.com/carbon-design-system/gatsby-starter-carbon-theme`
<pre>
mohit@Mohits-Mac-Pro:~/Documents$ npx gatsby new cp4d-managed  https://github.com/carbon-design-system/gatsby-starter-carbon-theme
info Creating new site from git: https://github.com/carbon-design-system/gatsby-starter-carbon-theme.git

Cloning into 'cp4d-managed'...
remote: Enumerating objects: 136, done.
remote: Counting objects: 100% (136/136), done.
remote: Compressing objects: 100% (124/124), done.
remote: Total 136 (delta 7), reused 79 (delta 1), pack-reused 0
Receiving objects: 100% (136/136), 6.76 MiB | 10.00 MiB/s, done.
success Created starter directory layout
info Installing packages...

npm WARN deprecated uuid@3.4.0: Please upgrade  to version 7 or higher.  Older versions may use Math.random() in certain circumstances, which is known to be problematic.  See https://v8.dev/blog/math-random for details.
npm WARN deprecated querystring@0.2.1: The querystring API is considered Legacy. new code should use the URLSearchParams API instead.
npm WARN deprecated @hapi/hoek@8.5.1: This version has been deprecated and is no longer supported or maintained
npm WARN deprecated @hapi/joi@15.1.1: Switch to 'npm install joi'
npm WARN deprecated svgo@1.3.2: This SVGO version is no longer supported. Upgrade to v2.x.x.
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated @hapi/topo@3.1.6: This version has been deprecated and is no longer supported or maintained
npm WARN deprecated @hapi/bourne@1.3.2: This version has been deprecated and is no longer supported or maintained
npm WARN deprecated @hapi/address@2.1.4: Moved to 'npm install @sideway/address'
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
npm WARN deprecated querystring@0.2.0: The querystring API is considered Legacy. new code should use the URLSearchParams API instead.
npm WARN deprecated source-map-resolve@0.5.3: See https://github.com/lydell/source-map-resolve#deprecated
npm WARN deprecated urix@0.1.0: Please see https://github.com/lydell/urix#deprecated
npm WARN deprecated chokidar@2.1.8: Chokidar 2 will break on node v14+. Upgrade to chokidar 3 with 15x less dependencies.
npm WARN deprecated source-map-url@0.4.1: See https://github.com/lydell/source-map-url#deprecated
npm WARN deprecated resolve-url@0.2.1: https://github.com/lydell/resolve-url#deprecated
npm WARN deprecated @types/vfile-message@2.0.0: This is a stub types definition. vfile-message provides its own type definitions, so you do not need this installed.
npm WARN deprecated core-js@2.6.12: core-js@<3.4 is no longer maintained and not recommended for usage due to the number of issues. Because of the V8 engine whims, feature detection in old core-js versions could cause a slowdown up to 100x even if nothing is polyfilled. Please, upgrade your dependencies to the actual version of core-js.
npm WARN deprecated fsevents@1.2.13: fsevents 1 will break on node v14+ and could be using insecure binaries. Upgrade to fsevents 2.
> fsevents@1.2.13 install /Users/mohit/Documents/cp4d-managed/node_modules/watchpack-chokidar2/node_modules/fsevents
> node install.js

No receipt for 'com.apple.pkg.CLTools_Executables' found at '/'.

No receipt for 'com.apple.pkg.DeveloperToolsCLILeo' found at '/'.

No receipt for 'com.apple.pkg.DeveloperToolsCLI' found at '/'.

gyp: No Xcode or CLT version detected!
gyp ERR! configure error
gyp ERR! stack Error: `gyp` failed with exit code: 1
gyp ERR! stack     at ChildProcess.onCpExit (/usr/local/lib/node_modules/npm/node_modules/node-gyp/lib/configure.js:351:16)
gyp ERR! stack     at ChildProcess.emit (events.js:400:28)
gyp ERR! stack     at Process.ChildProcess._handle.onexit (internal/child_process.js:277:12)
gyp ERR! System Darwin 21.1.0
gyp ERR! command "/usr/local/bin/node" "/usr/local/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js" "rebuild"
gyp ERR! cwd /Users/mohit/Documents/cp4d-managed/node_modules/watchpack-chokidar2/node_modules/fsevents
gyp ERR! node -v v14.17.6
gyp ERR! node-gyp -v v5.1.0
gyp ERR! not ok

> sharp@0.29.3 install /Users/mohit/Documents/cp4d-managed/node_modules/sharp
> (node install/libvips && node install/dll-copy && prebuild-install) || (node install/can-compile && node-gyp rebuild && node install/dll-copy)

sharp: Using cached /Users/mohit/.npm/_libvips/libvips-8.11.3-darwin-x64.tar.br

> node-sass@6.0.1 install /Users/mohit/Documents/cp4d-managed/node_modules/node-sass
> node scripts/install.js

Cached binary found at /Users/mohit/.npm/node-sass/6.0.1/darwin-x64-83_binding.node

> core-js@2.6.12 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/babel-runtime/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon:
> https://opencollective.com/core-js
> https://www.patreon.com/zloirock

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> core-js@3.20.3 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js:
> https://opencollective.com/core-js
> https://patreon.com/zloirock
> https://paypal.me/zloirock
> bitcoin: bc1qlea7544qtsmj2rayg0lthvza9fau63ux0fstcz

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> core-js-pure@3.20.3 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/core-js-pure
> node -e "try{require('./postinstall')}catch(e){}"


> gatsby-telemetry@2.14.0 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/gatsby-telemetry
> node src/postinstall.js || true


> @carbon/icons-react@10.45.0 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/@carbon/icons-react
> carbon-telemetry collect --install


> @carbon/pictograms-react@11.21.0 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/@carbon/pictograms-react
> carbon-telemetry collect --install


> carbon-components@10.51.0 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/carbon-components
> carbon-telemetry collect --install


> carbon-components-react@7.51.0 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/carbon-components-react
> carbon-telemetry collect --install


> node-sass@6.0.1 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/node-sass
> node scripts/build.js

Binary found at /Users/mohit/Documents/cp4d-managed/node_modules/node-sass/vendor/darwin-x64-83/binding.node
Testing binary
Binary is fine

> gatsby-cli@3.14.2 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/gatsby/node_modules/gatsby-cli
> node scripts/postinstall.js


> gatsby@3.14.6 postinstall /Users/mohit/Documents/cp4d-managed/node_modules/gatsby
> node scripts/postinstall.js

npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN eslint-config-react-app@6.0.0 requires a peer of babel-eslint@^10.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN tsutils@3.21.0 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dependencies yourself.
npm WARN ts-node@9.1.1 requires a peer of typescript@>=2.7 but none is installed. You must install peer dependencies yourself.
npm WARN acorn-import-assertions@1.8.0 requires a peer of acorn@^8 but none is installed. You must install peer dependencies yourself.
npm WARN @reach/router@1.3.4 requires a peer of react@15.x || 16.x || 16.4.0-alpha.0911da3 but none is installed. You must install peer dependencies yourself.
npm WARN @reach/router@1.3.4 requires a peer of react-dom@15.x || 16.x || 16.4.0-alpha.0911da3 but none is installed. You must install peer dependencies yourself.
npm WARN gatsby-plugin-sass@4.14.0 requires a peer of sass@^1.30.0 but none is installed. You must install peer dependencies yourself.
npm WARN gatsby-plugin-sass-resources@2.0.0 requires a peer of gatsby@^2.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN use-media@1.4.0 requires a peer of react@^16.8.1 but none is installed. You must install peer dependencies yourself.
npm WARN create-react-context@0.3.0 requires a peer of react@^0.14.0 || ^15.0.0 || ^16.0.0 but none is installed. You must install peer dependencies yourself.

added 2455 packages from 1207 contributors and audited 2455 packages in 374.037s

325 packages are looking for funding
  run `npm fund` for details

found 28 vulnerabilities (16 moderate, 11 high, 1 critical)
info Initialising git in cp4d-managed

hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint: 	git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
info Create initial git commit in cp4d-managed
info
Your new Gatsby site has been successfully bootstrapped. Start developing it by running:

  cd cp4d-managed
  gatsby develop

</pre>

### STEP 2
<pre>
mohit@Mohits-Mac-Pro:~/Documents$ cd cp4d-managed/
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ npm run dev

> example@2.1.1 dev /Users/mohit/Documents/cp4d-managed
> gatsby develop -H 0.0.0.0
warn Plugin gatsby-plugin-sass-resources is not compatible with your gatsby version 3.14.6 - It requires gatsby@^2.0.0
success open and validate gatsby-configs, load plugins - 1.909s
success onPreInit - 0.010s
success initialize cache - 0.076s
success copy gatsby files - 0.134s
success Compiling Gatsby Functions - 0.309s
success onPreBootstrap - 0.332s
success createSchemaCustomization - 0.127s
success Checking for changed pages - 0.002s
success source and transform nodes - 6.851s
success building schema - 0.644s
success createPages - 0.001s
success createPagesStatefully - 2.124s
info Total nodes: 259, SitePage nodes: 44 (use --verbose for breakdown)
success Checking for changed pages - 0.001s
success update schema - 0.112s
success write out redirect data - 0.002s
success Build manifest and related icons - 0.457s
success Build manifest and related icons - 0.390s
success onPostBootstrap - 1.009s
info bootstrap finished - 16.204s
success onPreExtractQueries - 0.001s
success extract queries from components - 0.457s
success write out requires - 0.007s
success run static queries - 0.048s - 8/8 167.59/s
success run page queries - 0.019s - 3/3 157.67/s
success Caching HTML renderer compilation - 73.297s
⠀
You can now view example in the browser.
⠀
  Local:            http://localhost:8000/
  On Your Network:  http://192.168.1.168:8000/
⠀
View GraphiQL, an in-browser IDE, to explore your site's data and schema
⠀
  Local:            http://localhost:8000/___graphql
  On Your Network:  http://192.168.1.168:8000/___graphql
⠀
Note that the development build is not optimized.
To create a production build, use gatsby build
⠀
success Building development bundle - 279.631s
success Writing page-data.json files to public directory - 0.367s - 3/44 119.80/s
</pre>

<img width="1402" alt="image" src="https://user-images.githubusercontent.com/13232792/150948012-cc1aaba7-5dd6-4ebb-b2f9-fe096ee075d8.png">


### STEP 3
Push the code to Git Repo
<pre>
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ git remote add origin https://github.com/ibm-iacs/cp4d-managed.git
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ git branch -M main
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ git push -u origin main
Enumerating objects: 137, done.
Counting objects: 100% (137/137), done.
Delta compression using up to 8 threads
Compressing objects: 100% (126/126), done.
Writing objects: 100% (137/137), 6.98 MiB | 1.05 MiB/s, done.
Total 137 (delta 8), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (8/8), done.
To https://github.com/ibm-iacs/cp4d-managed.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$
</pre>

### STEP 4
Install the gh-pages package 
<pre>
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ npm install gh-pages --save-dev
npm notice save gh-pages is being moved from dependencies to devDependencies
npm WARN @reach/router@1.3.4 requires a peer of react@15.x || 16.x || 16.4.0-alpha.0911da3 but none is installed. You must install peer dependencies yourself.
npm WARN @reach/router@1.3.4 requires a peer of react-dom@15.x || 16.x || 16.4.0-alpha.0911da3 but none is installed. You must install peer dependencies yourself.
npm WARN acorn-import-assertions@1.8.0 requires a peer of acorn@^8 but none is installed. You must install peer dependencies yourself.
npm WARN create-react-context@0.3.0 requires a peer of react@^0.14.0 || ^15.0.0 || ^16.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN eslint-config-react-app@6.0.0 requires a peer of babel-eslint@^10.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN gatsby-plugin-sass@4.14.0 requires a peer of sass@^1.30.0 but none is installed. You must install peer dependencies yourself.
npm WARN gatsby-plugin-sass-resources@2.0.0 requires a peer of gatsby@^2.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN ts-node@9.1.1 requires a peer of typescript@>=2.7 but none is installed. You must install peer dependencies yourself.
npm WARN tsutils@3.21.0 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dependencies yourself.
npm WARN use-media@1.4.0 requires a peer of react@^16.8.1 but none is installed. You must install peer dependencies yourself.

+ gh-pages@3.2.3
updated 1 package and audited 2468 packages in 13.598s

325 packages are looking for funding
  run `npm fund` for details

found 28 vulnerabilities (16 moderate, 11 high, 1 critical)
  run `npm audit fix` to fix them, or `npm audit` for details
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$

</pre>

### STEP 5 
Edit Package.json file
<pre>
*** package.json_old	Tue Jan 25 15:20:47 2022
--- package.json	Tue Jan 25 15:24:48 2022
***************
*** 4,9 ****
--- 4,10 ----
    "version": "2.1.1",
    "license": "Apache 2.0",
    "scripts": {
+     "deploy": "gatsby build --prefix-paths && gh-pages -d public",
      "dev": "gatsby develop -H 0.0.0.0",
      "dev:clean": "gatsby clean && gatsby develop -H 0.0.0.0",
      "build": "gatsby build",
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$
</pre>

### STEP 5 
Edit Gatsby config file
<pre>
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ diff -c gatsby-config.js_old gatsby-config.js
*** gatsby-config.js_old	Tue Jan 25 15:26:14 2022
--- gatsby-config.js	Tue Jan 25 15:28:27 2022
***************
*** 4,10 ****
      description: 'A Gatsby theme for the carbon design system',
      keywords: 'gatsby,theme,carbon',
    },
!   pathPrefix: `/gtc`,
    plugins: [
      {
        resolve: 'gatsby-plugin-manifest',
--- 4,10 ----
      description: 'A Gatsby theme for the carbon design system',
      keywords: 'gatsby,theme,carbon',
    },
!   pathPrefix: "/cp4d-managed",
    plugins: [
      {
        resolve: 'gatsby-plugin-manifest',
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$
</pre>


### STEP 6
npm run deploy
<pre>
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$ npm run deploy

> example@2.1.1 deploy /Users/mohit/Documents/cp4d-managed
> gatsby build --prefix-paths && gh-pages -d public

warn Plugin gatsby-plugin-sass-resources is not compatible with your gatsby version 3.14.6 - It requires gatsby@^2.0.0
warn Plugin gatsby-plugin-sass-resources is not compatible with your gatsby version 3.14.6 - It requires gatsby@^2.0.0
success open and validate gatsby-configs, load plugins - 1.961s
success onPreInit - 0.007s
info One or more of your plugins have changed since the last time you ran Gatsby. As
a precaution, we're deleting your site's cache to ensure there's no stale data.
success initialize cache - 0.253s
success copy gatsby files - 0.176s
success Compiling Gatsby Functions - 0.445s
success onPreBootstrap - 0.468s
success createSchemaCustomization - 0.169s
success Checking for changed pages - 0.001s
success source and transform nodes - 6.175s
success building schema - 0.684s
success createPages - 0.001s
success createPagesStatefully - 1.815s
info Total nodes: 258, SitePage nodes: 43 (use --verbose for breakdown)
success Checking for changed pages - 0.001s
success Cleaning up stale page-data - 0.004s
success update schema - 0.108s
success onPreExtractQueries - 0.001s
success extract queries from components - 0.423s
success write out redirect data - 0.002s
success Build manifest and related icons - 0.419s
success Build manifest and related icons - 0.359s
success onPostBootstrap - 0.937s
info bootstrap finished - 17.775s
success run static queries - 0.055s - 8/8 144.42/s
success run page queries - 0.024s - 43/43 1826.37/s
success write out requires - 0.005s
success Building production JavaScript and CSS bundles - 104.617s
success Rewriting compilation hashes - 0.022s
success Writing page-data.json files to public directory - 0.049s - 43/44 902.46/s
success Caching JavaScript and CSS webpack compilation - 24.014s
success Building HTML renderer - 66.140s
success Building static HTML for pages - 1.385s - 43/43 31.04/s
success Delete previous page data - 0.003s
success onPostBuild - 0.002s
success Caching HTML renderer compilation - 7.261s
info Done building in 197.387880096 sec

Published
mohit@Mohits-Mac-Pro:~/Documents/cp4d-managed$

</pre>




