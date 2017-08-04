# GitHub discussions about using Promises

**Goal:** Identify reasons why developers decide to use or not to use Promises over callbacks.

**Method:** Search popular JavaScript GitHub repositories for discussions

**The search query used:** `promise callback language:Javascript stars:>30 comments:>5`

**Search Result:**  4,342 issues

**Full Results:** [link](https://github.com/search?utf8=%E2%9C%93&q=promise+callback+language%3AJavascript+stars%3A%3E30+comments%3A%3E5&type=Issues&ref=searchresults)

**Some selected results:**

* https://github.com/share/ShareJS/issues/268
* https://github.com/bandwidthcom/node-bandwidth/issues/11
* https://github.com/strongloop/loopback/issues/418
* https://github.com/jashkenas/backbone/pull/3729
* https://github.com/brianc/node-postgres/issues/694
* https://github.com/auth0/node-jsonwebtoken/issues/111
* https://github.com/jashkenas/backbone/pull/3651
* https://github.com/facebook/react/issues/2642
* https://github.com/Hexagon/node-telldus/issues/17
* https://github.com/GoogleCloudPlatform/gcloud-node/issues/551
* https://github.com/gladiusjs/gladius-core/issues/127

# Examples from GitHub issues

**The search query used:** `Refactor promises language:Javascript stars:>20 type:issue`

**Search Result:**  351 issues

**Full Results:** [link](https://github.com/search?q=Refactor+promises+language%3AJavascript+stars%3A%3E20+type%3Aissue&ref=searchresults&type=Issues&utf8=%E2%9C%93)

**Some selected results:**

* https://github.com/ArtskydJ/convert-and-seed-audio/issues/5    
>There is too much error-handling noise.  
>Use promises to clean up the code. Do not expose a promise-based api, though.

* https://github.com/strongloop/express/issues/2259  
> now that promises are going mainstream, i'm trying to think of how to make express more async friendly. an idea is to use promises.

* https://github.com/grncdr/node-any-db/issues/66
> Are there any plans for Promise support, alongside the callbacks and streams?
> Proper Promise support in any-db and any-db-transaction would be really nice :)

* https://github.com/aerospike/aerospike-client-nodejs/issues/78
>Do you have any plans to support Promise in the official client driver? I've made one for my own projects (aerospike-p), but, I guess many others have the same needs.

* https://github.com/yahoo/fetchr/issues/111  
>Just curious if there will be support for promises in the plugin and/or why they were left out?

* https://github.com/fixjs/define.js/issues/7   
> Me too believe Promises are the future, but it seems that you need to make the users aware of what Promise library they should use or native browser Promises if supported.

* https://github.com/mstaessen/angular-phonegap/issues/10
> This will be much better to use promises in your library.

* https://github.com/meetfinch/decking/issues/18
> Just wanted to check what your attitude towards using promises to manage asynchronous calls in decking is.
> We've recently converted pretty large internal codebases from async.js to promises and the code became smaller, more declarative, and cleaner at the same time.

* https://github.com/FredrikNoren/ungit/issues/603
> So this is something that is purely for devs but I think it is about time to do this.
> i.e. git-task is a great candidate to take full advantage of promises and it would have made implementation of #602 much easier.

* https://github.com/Thuzi/facebook-node-sdk/issues/94
> Since promises will be native in ES6 and currently methods do not return to anything important, we could return a Promise using any polyfill. Opinions?

* https://github.com/auth0/node-jsonwebtoken/issues/111
> Methods should return a Promise.

* https://github.com/fdaciuk/ajax/issues/2
> Any plans on following Promises/A+ spec?

* https://github.com/bem/bem-core/issues/1095
> Support native promises
> node.js and most browsers already have native support for promises.

* https://github.com/lapwinglabs/x-ray/issues/62
> Add promise support

* https://github.com/strongloop/loopback/issues/418
> Support promises

* https://github.com/BryanDonovan/node-cache-manager/issues/24
> Native promises are already supported in nodejs 0.12. I think all methods should return promise. 

* https://github.com/Valve/fingerprintjs2/issues/13
> Return Promise. If native ES6 promise available.

* https://github.com/alertifyjs/alertify.js/issues/32
> add a new promise aware api.

* https://github.com/addyosmani/psi/issues/56
> Add promise API option? 

* https://github.com/hacksparrow/mongoose-pages/issues/5
> Mongoose supports promises natively. Would be helpful if mongoose-pages did too.



# Examples from Git commits / pull requests

**The search query used:** `Refactor promises language:Javascript stars:>20 type:pr`

**Search Result:**  451 Pull Requests

**Full Results:** [link](https://github.com/search?utf8=%E2%9C%93&q=Refactor+promises+language%3AJavascript+stars%3A%3E20+type%3Apr&type=Issues&ref=searchresults)

**Some selected results:**
* https://github.com/Narzerus/yakuza/pull/25
> Add promise support for the http object

* https://github.com/jaredhanson/passport/pull/243  
> Add support for promises on req.login 

* https://github.com/db-migrate/node-db-migrate/pull/194  
> These changes enable the use of promises in migrations. For example..

* https://github.com/jonkemp/inline-css/pull/6  
> any interest into converting the library to use promises?

* https://github.com/RitsC/PrintArea/pull/27
> return promise?

* https://github.com/sandfox/node-hapi-redis/pull/7
> It would be awesome if you could merge this pull request to load bluebird promise support. I wrote a test case for it as well.

* https://github.com/Mashape/unirest-nodejs/pull/60
> appended an exec() method to Request, thus will return a Promise object.

* https://github.com/Financial-Times/spoor-enrichment/pull/45
> Promises

* https://github.com/angular-gantt/angular-gantt/pull/438
> Added promise support in drawTaskHandler 

* https://github.com/rakeshpai/pi-gpio/pull/15
> Promises Refactor

* https://github.com/PixnBits/karma-selenium-webdriver-launcher/pull/6
> We'd like to change getDriver() so that it can optionally return a promise. This would be useful for cases where asynchronous operations need to run before the driver can be returned.


