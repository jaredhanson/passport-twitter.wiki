Passport-Twitter is packaged and delivered as a module for [Node](http://nodejs.org).

## Increment Version

Prior to building a release package, the version number should be incremented.  This is done by modifying the version information in the following files:

  - `version` field in _package.json_
  - `exports.version` property in _lib/passport-twitter/index.js_.

## Smoke Test

As recommended in the [npm Developer Guide](http://npmjs.org/doc/developers.html), a basic check should be conducted to ensure that the package will install.  This can be done by creating a directory, and attempting to install Passport-Local locally.

    $ mkdir passport-twitter-test
    $ cd passport-twitter-test
    $ npm install ../passport-twitter

A more exhaustive check will ensure that the package can be used by an application.  This can be done by running an example application.

    $ mkdir passport-twitter-test
    $ cd passport-twitter-test
    $ cp -R ../passport-twitter/examples/signin signin
    $ cd login
    $ npm install ../../passport-twitter
    $ npm install
    $ node app.js

## Version Control Tag

When the source code is stable and prepared for release, the version should be tagged in the Git repository.

    $ git tag -a v0.1.0 -m "Tag version 0.1.0."
    $ git push origin v0.1.0

## Publish Package

After the version has been tagged in the Git repository, the snapshot can be checked-out and published to the [npm](http://npmjs.org/) registry.

    $ git checkout v0.1.0
    $ npm publish