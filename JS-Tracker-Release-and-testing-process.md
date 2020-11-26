## Introduction

This page covers the topic of the release process of @jitsu/eventnative npm module and local prebuilt browser packages. The main goal of this page is to make sure that the quality of published npm packages is high enough. This guide can be used both for final production
release and verifying pull requests.

If you're sending a pull request, please make sure you went through all verification steps

## Understanding build process

We use rollup.js to make both ESM and CJS modules, package.json publishes them both. In addition, we build track.js and inline.js which a browser prebuilt packages. They are not published but bundled with EventNative Go server

## Steps

* Bump a version in package json (e.g. 1.0.2 → 1.0.3 — further referenced as {VERISON})

In `eventnative/web`:

* Run `npm i && npm run build && npm publish --dry-run` to make sure the build works
* Run `npm link` to publish package locally
* Run `npm run devserver` and keep the tab open

In `test-app`

* Run `npm link @jitsu/eventnative`

Finalize:

* Run `npm i && npm run build && npm publish` after tests

Run `npm login` before publishing. Credentials are available for EventNative core developers

## Testing npm integration

* Use any simple web-app generator, [create-react-app](https://reactjs.org/docs/create-a-new-react-app.html) (further examples are given for create reactapp)
* Add `"@jitsu/eventnative": "^{VERSION}"` to the dependencies section of package.json, run `npm i` to make sure install works
* Open src/App.js and add the `const eventN = require('@jitsu/eventnative');` to import section
* Add following piece of code to App() function

```
 eventN.init({
    "key": "test_key", 
    "tracking_host": "localhost"
  });
  eventN.track('pageview');
```
* Open `npm dev` console and check that event JSON made it to localhost. Also, make sure that console doesn't include any errors
* Do the same steps but with EJS import `import eventN from '@ksense/eventnative`

## Testing prebuild browser packages

* Open [EventNative demo page](http://track-demo.ksense.co.s3-website-us-east-1.amazonaws.com/)
* Make sure that `npm run devserver` is live
* Test different scenarios. For segment use `tDIdbZuZy4wcASeWFLGUbYZu1Cozx22M` as a key. For GA: `UA-139969969-2`