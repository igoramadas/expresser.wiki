Expresser has its core principles changed on v4. Up to v3, it adopted a "do-it-all" and "try-it-all" approach. It was bloated. On v4, which was built almost from the ground up, it includes only the very essential feature set which should be required by any standard Express application, be it a REST API or a full-fledged website.

## expresser-legacy

The easiest way to migrate v3 apps to v4 is by using the `expresser-legacy` adapter.
To install:

    $ npm install expresser-legacy

And then to setup:

    let expresser = require("expresser")
    let expresserLegacy = require("expresser-legacy")
    
    expresserLegacy.init(expresser)

### Supported plugins

The following plugins from v3 are fully supported when using expresser-legacy:

* expresser-aws
* expresser-mailer
* expresser-metrics
* expresser-swagger

Other plugins had very little usage (data from NPM and GitHub) so no guarantees that they will work.

## Getting rid of legacy code

Some of the features previously available in Expresser were decoupled and are now separate modules:

* **Logger** expresser.logger can be replaced by [Anyhow](https://npmjs.com/package/anyhow)
* **Settings** expresser.settings can be replaced by [SetMeUp](https://npmjs.com/package/setmeup)
* **Utils** expresser.utils can be replaced by [JAUL](https://npmjs.com/package/jaul)
* **Metrics** expresser-metrics plugin can be replaced by [Monitorado](https://npmjs.com/package/monitorado)