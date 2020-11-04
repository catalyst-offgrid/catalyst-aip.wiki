## Setting up locally

AIP is developed using Node JS and React. To get started, ensure you have Node JS installed on your computer. We recommend using [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md) to manage multiple versions of Node.


1. Setup nvm and Node
- Setup nvm, follow the [guide here](https://github.com/nvm-sh/nvm/blob/master/README.md)
- Clone this repo `git clone https://github.com/developmentseed/catalyst-aip.git`
- Change directory into the repo. `cd catalyst-aip`
- Setup the appropriate node version by running `nvm install`


2. Install dependencies
- `yarn install`


3. **Add the environment variables**
- The `.env.example` file is a sample for the environment variable necessary to run the application.
- `cp .env.example .env.development` to use with `yarn develop`
- `cp .env.example .env.production` to use with `yarn build` — see the Deploying section.


4. Start the application
- `yarn develop`  and visit http://localhost:8000
## Deploying

Currently, the application is automatically deployed to a service called [Surge](https://surge.sh/). Surge is a simple way to publish websites directly with a single command. This is setup using Github Actions. Any commit to the `main` branch will deploy the application.

## Quality Assurance

We use a set of rigorous rules and tests for QA of the code base. This include unit tests and linters. 

### Formatting
This project uses [Prettier](https://prettier.io/docs/en/why-prettier.html) to standardise code formatting. This eliminates the need to discuss style in code review. The rules applied are configured in the [.prettierrc](https://github.com/developmentseed/catalyst-aip/blob/develop/docs/.prettierrc) file. It is recommended to allow your editor to format on save. You can run `yarn format` to apply the formatting rules to all files.

### Linting
This project uses [ESLint](https://eslint.org/docs/user-guide/getting-started) for identifying and reporting on patterns found in ECMAScript/JavaScript code, with the goal of making code more consistent and avoiding bugs. The rules applied are configured in the [.eslintrc.js](https://github.com/developmentseed/catalyst-aip/blob/develop/docs/.eslintrc.js) file.

You can run `yarn lint` to check for linting errors in all javascript files, or run `yarn lint:fix` to apply automatic fixes to the code.

### Testing
Our testing setup uses [jest](https://jestjs.io/) and [cypress](https://docs.cypress.io/guides/overview/why-cypress.html#In-a-nutshell). You can run the test suits with `yarn test` and `yarn cy:run`, respectively.
