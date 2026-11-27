![bitcore-public-client REST client library](assets/bitcore-wallet-banner-desktop-wallet-grey.webp)

# bitcore-public-client REST client library

JavaScript client for the public Bitcore API facade, with an async method for every endpoint.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


The downloads above are the companion Bitcore Wallet desktop application. This repository is the client library that applications use to talk to the public API.

## What this repository does

The library wraps a REST API in plain JavaScript methods. Instead of assembling a URL, a query string and a callback for every call, an application calls a named method with its parameters and receives the parsed response, so the request plumbing stays in one place.

The api module defines the endpoints and the request shape, the common folder holds the constants, the defaults and the small utilities that every call shares, and the errors folder maps HTTP failures onto named error types with their specifications. A log module keeps request tracing out of the calling code, and the index file assembles the public surface. The same source runs in Node and in the browser, which is why the package depends on both request and browser-request and ships a browserify bundle alongside the CommonJS entry point.

Responses are returned as data rather than as raw text, and failures arrive as typed errors, so a caller can distinguish a rejected parameter from a network problem without inspecting a status code.

## Who uses it

Applications that need public API data without a server of their own use the library directly: a wallet showing exchange rates, a checkout page creating an invoice, a dashboard reading settlement history. Because the public facade needs no secret key for read-only calls, the client is also the quickest way to explore what the API returns.

The package is published for both npm and bower, which reflects the two audiences it was built for: Node services and browser applications that load the prebuilt bundle.

## Setup

Install from npm and require the client:

```bash
npm install bitpay-public-client
```

```js
var Client = require('bitpay-public-client');
var client = new Client();

client.getRate('BTC', 'USD', function (err, rate) {
  if (err) return console.error(err);
  console.log(rate);
});
```

The Gruntfile and Makefile drive the build and the documentation step, and the browser bundles at the repository root are generated from the same source. The test suite uses mocha with sinon and supertest, and coverage is reported through istanbul and coveralls.

## Contents

- index.js is the Node entry point that re-exports the library.
- lib/api.js defines the endpoint methods and the request construction.
- lib/common/constants.js, defaults.js, index.js and utils.js hold the shared values and helpers.
- lib/errors/index.js and spec.js define the typed errors and the messages that describe them.
- lib/log.js provides the optional request logging.
- lib/index.js assembles the public surface used by both entry points.
- bitpay-public-client.js and bitpay-public-client.min.js are the browser builds.
- Gruntfile.js, Makefile and bower.json cover the build, the docs and the browser package.

## How the pieces fit

Every call follows the same path: a method in the api module builds a request from its arguments, the common defaults fill in the base URL and headers, the transport layer sends it through request in Node or browser-request in the browser, and the response is parsed before it returns. Errors are converted at that boundary, so calling code never sees a raw status code.

The split between the Node and browser builds is only in the transport and the bundle. The endpoint definitions, the error types and the parsing logic are shared, which is what keeps the two builds behaving the same way.

## A typical integration

An application that shows a live exchange rate creates one client when it starts and keeps it for the life of the process. When a page renders, it calls the rate method with the pair it needs, receives the parsed result, and renders the number. When the network is slow, the call fails with a typed error that the page can distinguish from a rejected parameter, so the interface can say that the rate is unavailable instead of showing a blank field.

The same client covers the write side. Creating an invoice, reading its status and listing settlements are separate methods on the same object, and each returns the response body as data. Because the client holds no secret key for the public facade, it can be constructed in a browser bundle as easily as in a Node service, which is why the package ships both builds from one source tree.

## Documentation and license

The generated documentation is built from the source comments with jsdox, and the README header file is prepended to it during the docs task, which is why the published README carries the package badge row at the top. The library is published under the MIT license declared in package.json, and the LICENSE file at the root keeps the upstream notice as published. Issues about the client belong in this repository, and questions about the wallet application belong in the [Bitcore Wallet repository](https://github.com/bitcore-projects/Bitcore-Wallet).
