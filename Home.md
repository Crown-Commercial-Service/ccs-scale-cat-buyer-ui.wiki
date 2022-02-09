Welcome to the ccs-scale-cat-buyer-ui wiki!
# CCS Scale CaT Buyer UI

## Getting Started

### Prerequisites

Running the application requires the following tools to be installed in your environment:

- [Node.js](https://nodejs.org/) v16.13.1 or later 

### Running the application

Install dependencies by executing the following command:

```bash
$ npm install
```

```bash
$ npm configure
```

Run:

```bash
$ npm start
```

Or for windows PC

```bash
$ npm start:win
```

The applications's home page will be available at http://localhost:3000

## Developing

### Code style

We use [ESLint](https://github.com/typescript-eslint/typescript-eslint)
alongside [sass-lint](https://github.com/sasstools/sass-lint)

Running the linting:

```bash
$ npm run lint
```
Running the unit test case:

```bash
$ npm run test:routes
```
### Running the tests

This template app uses [mocha](https://mochajs.org/) as the test engine. You can run unit tests by executing
the following command:

Running accessibility tests:

```bash
$ npm run test:a11y
```

Make sure all the paths in your application are covered by accessibility tests (see [a11y.ts](src/test/a11y/a11y.ts)).

### Healthcheck

The application exposes a health endpoint (https://localhost:3000/health), created with the use of
[Nodejs Healthcheck](https://github.com/hmcts/nodejs-healthcheck) library. This endpoint is defined
in [health.ts](src/main/routes/health.ts) file. Make sure you adjust it correctly in your application.
In particular, remember to replace the sample check with checks specific to your frontend app,
e.g. the ones verifying the state of each service it depends on.

## Provisioning

### Local initialisation & provisioning 

You need to have values for below environment variables (in hosted env it will come from gov PaaS environment variable). If you are using the MacBook you can have below values in bash_profile, if you are using windows laptop create .env file in the root folder and put below values init. 

```bash
AUTH_SERVER_CLIENT_ID=<value>
AUTH_SERVER_CLIENT_SECRET=<value>
AUTH_SERVER_BASE_URL=<value>
CAT_URL=http://localhost:3000
TENDERS_SERVICE_API_URL=<value>
LOGIT_API_KEY=<value>
REDIS_HOST=<value>
REDIS_PORT=<value>
SESSION_SECRET=<value>
AGREEMENTS_SERVICE_API_URL=<value>
CONCLAVE_WRAPPER_API_KEY=<value>
CONCLAVE_WRAPPER_API_BASE_URL=<value>
GOOGLE_TAG_MANAGER_ID=<value>
GOOGLE_SITE_TAG_ID=<value>
ROLLBAR_ACCESS_TOKEN=<value>
ROLLBAR_HOST=local
```
Use below commands to get the env values.

```bash
cf login --sso
cf env dev-ccs-scale-cat-buyer-ui
```
You need to have Redis local instance running in your PC, if no then update REDIS_HOST value with the hosed Redis service.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details
