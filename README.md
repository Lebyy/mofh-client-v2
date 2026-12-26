<h1 align="center">mofh-client-v2</h1>
<p align="center">
  <img src="assets/banner.svg" alt="mofh-client-v2 banner: a server-side Node.js client for MyOwnFreeHost with six async methods" width="100%">
</p>
<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-server--side-3C873A?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <a href="package.json"><img alt="MIT declared in package.json" src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge"></a>
  <img alt="axios 0.18" src="https://img.shields.io/badge/axios-0.18-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
  <img alt="xml2js 0.4.19" src="https://img.shields.io/badge/xml2js-0.4.19-64748B?style=for-the-badge">
</p>

A small server-side JavaScript client for MyOwnFreeHost. This checkout uses the package name `mofh-client` and version `1.0.2`, and exports six async functions that call the MyOwnFreeHost XML API and resolve to JSON strings.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: .env credentials go through index.js and axios to the MyOwnFreeHost XML API, which returns a JSON string with success, message, and error fields." width="100%">
</p>

## 🧩 API

| Method | Arguments | Purpose |
| --- | --- | --- |
| `getUserDomains` | `username` | Lists a user's domains and their status. |
| `getAvailability` | `domain` | Checks whether a domain is available. |
| `createAccount` | `username`, `password`, `email`, `domain`, `plan` | Creates a hosting account on the selected plan. |
| `resetPassword` | `username`, `password` | Sets a new account password. |
| `suspendAccount` | `username`, `reason` | Suspends an account with a reason. |
| `unsuspendAccount` | `username` | Unsuspends an account. |

Each function is `async` and returns a JSON string with `success`, `message`, and `error` fields. The shape of `message` varies by method; see the JSDoc in [`index.js`](index.js).

## 🔧 Setup

```sh
npm install
```

Create a `.env` file with the API credentials. The module loads `dotenv` when it is required:

```env
mofh_api_user=your_api_user
mofh_api_key=your_api_key
```

```js
const mofh = require('./index.js');

(async () => {
  const result = await mofh.getAvailability('example.com');
  console.log(result);
})();
```

## 📝 Notes

- The client sends requests to MOFH endpoint such as `https://panel.myownfreehost.net:2087/xml-api/getuserdomains.php` with `axios` and parses XML responses with `xml2js`.
- `index.js` sets `rejectUnauthorized: false` on the HTTPS agent, which disables TLS certificate verification.
- `package.json` declares the MIT license; this repository has no separate `LICENSE` file. Its `repository` field points to an upstream GitHub path, while this checkout lives at [Lebyy/mofh-client-v2](https://github.com/Lebyy/mofh-client-v2).

## 🔗 Files

- [index.js](index.js) — client implementation.
- [package.json](package.json) — package metadata and dependencies.
- [Lebyy/mofh-client-v2](https://github.com/Lebyy/mofh-client-v2)
