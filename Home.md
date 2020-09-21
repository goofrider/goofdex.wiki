# goofdex

[[Test Page]]

* [bower/search](https://github.com/bower/search)
* [bower/search-server](https://github.com/bower/search-server)
* [braumeister.org](https://github.com/koraktor/braumeister.org)
* [brewformulas.org](https://github.com/zedtux/brewformulas.org)
* github-lod
* npm-registry-couchapp
* [npmsearch](https://github.com/solids/npmsearch)
* pypioncouch
* [rubygems-crawler](https://github.com/openmosix/rubygems-crawler)
* [rubygems-search](https://github.com/openmosix/rubygems-search)


## NPM registry on CouchDB 


- http://isaacs.iriscouch.com/registry  250GB!!!
- https://fullfatdb.npmjs.com/registry  130GB
- https://skimdb.npmjs.com/registry     600MB



https://bower-component-list.herokuapp.com
https://bower-component-list.herokuapp.com/keyword/web-components
https://bower.herokuapp.com/packages

### Rubygems API

    $ curl https://rubygems.org/api/v1/gems/rails.json
	
	{
	    "authors": "David Heinemeier Hansson",
	    "bug_tracker_uri": "http://github.com/rails/rails/issues",
	    "dependencies": {
	        "development": [],
	        "runtime": [
			 {
		        "name": "actionmailer",
		        "requirements":"= 3.2.1"
		      },....
	        ]
	    },
	    "documentation_uri": "http://api.rubyonrails.org",
	    "downloads": 36739161,
	    "gem_uri": "http://rubygems.org/gems/rails-4.1.3.gem",
	    "homepage_uri": "http://www.rubyonrails.org",
	    "info": "Ruby on Rails is a full-stack web framework optimized for programmer happiness and sustainable productivity. It encourages beautiful code by favoring convention over configuration.",
	    "licenses": [
	        "MIT"
	    ],
	    "mailing_list_uri": "http://groups.google.com/group/rubyonrails-talk",
	    "name": "rails",
	    "platform": "ruby",
	    "project_uri": "http://rubygems.org/gems/rails",
	    "source_code_uri": "http://github.com/rails/rails",
	    "version": "4.1.3",
	    "version_downloads": 1181,
	    "wiki_uri": "http://wiki.rubyonrails.org"
	}
	
	
	$ curl 'https://rubygems.org/api/v1/search.json?query=cucumber'
	
	
    {
        "authors": "Aslak Helles\u00f8y",
        "bug_tracker_uri": "https://github.com/cucumber/cucumber/issues",
        "dependencies": {
            "development": [
		    {
		           "name": "actionmailer",
		           "requirements":"= 3.2.1"
		         },....
            ],
            "runtime": [
            ]
        },
        "documentation_uri": "http://cukes.info",
        "downloads": 5807556,
        "gem_uri": "http://rubygems.org/gems/cucumber-1.3.15.gem",
        "homepage_uri": "http://cukes.info",
        "info": "Behaviour Driven Development with elegance and joy",
        "licenses": [],
        "mailing_list_uri": "http://groups.google.com/group/cukes",
        "name": "cucumber",
        "platform": "ruby",
        "project_uri": "http://rubygems.org/gems/cucumber",
        "source_code_uri": "http://github.com/cucumber/cucumber/tree/master",
        "version": "1.3.15",
        "version_downloads": 180639,
        "wiki_uri": "http://wiki.github.com/cucumber/cucumber"
    },...
	
	
- Latest index (newest versions for a given gem on a given platform)
- Big index (all versions for all gems on all platforms)
- Prerelease index (only prerelease gems for all gems on all platforms)
	
	http://rubygems.org/latest_specs.4.8.gz
    http://rubygems.org/specs.4.8.gz
	http://rubygems.org/prerelease_specs.4.8.gz
	
Once unzipped/unpacked, the entries in that array usually look like:

	Marshal.load(Gem.gunzip(File.read("specs.4.8.gz")))
	
	["rails", Gem::Version.new("3.0.3"), "ruby"]
	
	Depgendancies
	
	http://rubygems.org/api/v1/dependencies?gems=[COMMA DELIMITED GEM NAMES]


### PYPI
	
https://pypi.python.org/simple/

    <a href...>package-name</a><br>

https://pypi.python.org/simple/Django/

	<html>
		<head>
			<title>Links for Django</title>
			<meta name="api-version" value="2">
		</head>
		<body>
			<h1>Links for Django</h1>
			<p>
				<a href="../../packages/any/D/Django/Django-1.5.2-py2.py3-none-any.whl#md5=07f0d2d42162945d0ad031fc9737847d" rel="internal">Django-1.5.2-py2.py3-none-any.whl</a><br>
				<a href="../../packages/any/D/Django/Django-1.5.8-py2.py3-none-any.whl#md5=1e3418bd1d6f9725a3d1264c9352f2a1" rel="internal">Django-1.5.8-py2.py3-none-any.whl</a><br>
				<a href="../../packages/any/D/Django/Django-1.6.1-py2.py3-none-any.whl#md5=c7b7a4437b36400f1c23953e9700fd29" rel="internal">Django-1.6.1-py2.py3-none-any.whl</a><br>
				<a href="../../packages/any/D/Django/Django-1.6.2-py2.py3-none-any.whl#md5=3bd014923e85df771b34d12c0ab3c9e1" rel="internal">Django-1.6.2-py2.py3-none-any.whl</a><br>
				<a href="../../packages/any/D/Django/Django-1.6.5-py2.py3-none-any.whl#md5=2bcdb4729f9f358b0925b532eef0a8ff" rel="internal">Django-1.6.5-py2.py3-none-any.whl</a><br>
				<a href="../../packages/py2.py3/D/Django/Django-1.6-py2.py3-none-any.whl#md5=1078059a13d83a091e952917d22da9af" rel="internal">Django-1.6-py2.py3-none-any.whl</a><br>
				<a href="../../packages/py2.py3/D/Django/Django-1.6.3-py2.py3-none-any.whl#md5=e5937a962ce1298ac67d1aa7484883a6" rel="internal">Django-1.6.3-py2.py3-none-any.whl</a><br>
				<a href="../../packages/py2.py3/D/Django/Django-1.6.4-py2.py3-none-any.whl#md5=8093262e13535869720d7100aed72fd6" rel="internal">Django-1.6.4-py2.py3-none-any.whl</a><br>
				<a href="../../packages/source/D/Django/Django-1.1.3.tar.gz#md5=52848c23dbc120fe0b2a8e7189b20306" rel="internal">Django-1.1.3.tar.gz</a><br>
				<a href="../../packages/source/D/Django/Django-1.1.4.tar.gz#md5=e818668acc4de944f85e494ac80f1e7d" rel="internal">Django-1.1.4.tar.gz</a><br>
				<a href="../../packages/source/D/Django/Django-1.2.1.tar.gz#md5=2351efb20f6b7b5d9ce80fa4cb1bd9ca" rel="internal">Django-1.2.1.tar.gz</a><br>
				... <a href="../../packages/source/D/Django/Django-1.6.5.tar.gz#md5=e4c5b2d35ecb3807317713afa70a0c77" rel="internal">Django-1.6.5.tar.gz</a><br>
				<a href="../../packages/source/D/Django/Django-1.6.tar.gz#md5=65db1bc313124c3754c89073942e38a8" rel="internal">Django-1.6.tar.gz</a><br>
			</p>
		</body>
	</html>
	
	
https://pypi.python.org/pypi?%3Aaction=index

    package-name latest-version | desc

https://pypi.python.org/pypi?:action=doap&name=collective.recipe.ropeproject&version=1.0b3  (XML)

entity:

https://pypi.python.org/pypi/Glances/2.0.1  or
https://pypi.python.org/pypi/Glances/

https://pypi.python.org/pypi?%3Aaction=list_classifiers

	Development Status :: 1 - Planning
	Development Status :: 2 - Pre-Alpha
	Development Status :: 3 - Alpha
	Development Status :: 4 - Beta
	Development Status :: 5 - Production/Stable
	Development Status :: 6 - Mature
	Development Status :: 7 - Inactive


https://pypi.python.org/pypi?%3Aaction=browse

	ul group-name
	li category-name (count)

### bower search server

**stuck after downloading bower registry json list**

- [Register a new OAuth app](https://github.com/settings/applications/new) on GitHub. This is needed since GitHub allows more API usage for registered apps.

- Set the environment variables `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` from your newly created app. Remember set the `NODE_ENV` to `production` when you deploy.

- Run `npm start`

You can change the port by setting the `PORT` environment variable.


### bower search

    $ npm install
    $ bower install
    $ grunt serve

Open http://localhost:9001 in your browser.


### braumeister.org


```bash
mongo
> use braumeister
> db.addUser("braumeister", "braumeister")
```

After that you can run the following commands to run the application locally:

```ruby
bundle install
rake db:seed
foreman start


### npm-registry-couchapp



You need CouchDB version 1.4.0 or higher.  1.5.0 or higher is best.

Once you have CouchDB installed, create a new database:

    curl -X PUT http://localhost:5984/registry

You'll need the following entries added in your `local.ini`

```ini
[couch_httpd_auth]
public_fields = appdotnet, avatar, avatarMedium, avatarLarge, date, email, fields, freenode, fullname, github, homepage, name, roles, twitter, type, _id, _rev
users_db_public = true

[httpd]
secure_rewrites = false

[couchdb]
delayed_commits = false
```

Clone the repository if you haven't already, and cd into it:

    git clone git://github.com/npm/npm-registry-couchapp
    cd npm-registry-couchapp

Now install the stuff:

    npm install

Sync the ddoc to `_design/scratch`

    npm start \
      --npm-registry-couchapp:couch=http://admin:password@localhost:5984/registry

Next, make sure that views are loaded:

    npm run load \
      --npm-registry-couchapp:couch=http://admin:password@localhost:5984/registry

And finally, copy the ddoc from `_design/scratch` to `_design/app`

    npm run copy \
      --npm-registry-couchapp:couch=http://admin:password@localhost:5984/registry

Of course, you can avoid the command-line flag by setting it in your
~/.npmrc file:

    _npm-registry-couchapp:couch=http://admin:password@localhost:5984/registry

The `_` prevents any other packages from seeing the setting (with a
password) in their environment when npm runs scripts for those other
packages.

#### Replicating the Registry

To replicate the registry **without attachments**, you can point your
CouchDB replicator at <https://skimdb.npmjs.com/registry>.  Note that
attachments for public packages will still be loaded from the public
location, but anything you publish into your private registry will
stay private.

To replicate the registry **with attachments**, you can point your
CouchDB replicator at <https://fullfatdb.npmjs.com/registry>.


### npmsearch.com

This is the code that powers [npmsearch.com](http://npmsearch.com), which provides a clean interface to searching pseudo-rated node packages from npm.


#### Setup Elasticsearch

See the [elasticsearch docs](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup.html) for setting up a node

```bash

##### create a registry index
curl -XPUT http://localhost:9200/registry

##### setup the package field mappings
curl -XPUT http://localhost:9200/registry/package/_mapping -d'
{
  "package" : {
    "properties" : {
      "name" : {
        type: "multi_field",
          fields : {
            name : { type : "string", index : "analyzed" },
            untouched : { type : "string", index : "not_analyzed" }
          }
        }
      }
    }
  }
}
'

curl -XPUT http://localhost:9200/registry/package/_mapping -d'
{
  "package" : {
    "properties" : {
      rating : {
        type: "multi_field",
        fields : {
          rating : { type: "double", index : "analyzed" },
          untouched: {type: "double", index: "not_analyzed" } 
        }
      }
    }
  }
}
'

```

##### pipe the npm registry into elasticsearch

```

npm2es --couch="http://isaacs.iriscouch.com/registry" --es="http://localhost:9200/registry"

```

##### run the server

```

node bin/server.js --es="http://localhost:9200/registry"

```

##### compute ratings

```

node bin/rating.js --es="http://localhost:9200/registry"

```

### pypioncouch

**Code doesn't work**

You can do something like that for a full import. This **will** take long,
because it's fetching all the projects at pypi and importing their metadata::

    $ pypioncouch --fullimport http://your.couchdb.instance/
    
If you already have the data on your couchdb instance, you can just update it
with the last informations from pypi. **However, I recommend to just replicate
the principal node, hosted at http://couchdb.notmyidea.org/pypi/**, to avoid
the duplication of nodes::

    $ pypioncouch --update http://your.couchdb.instance/
    
    
