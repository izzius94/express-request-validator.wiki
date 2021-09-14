[![npm version](https://badge.fury.io/js/@izzius94%2Fexpress-request-validator.svg)](https://badge.fury.io/js/@izzius94%2Fexpress-request-validator)
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)

This library use [validatorjs](https://www.npmjs.com/package/validatorjs) to implement a similar way to validate incoming request in a similar way of [laravel](https://laravel.com/docs/8.x/requests).

# Installation

**Using npm**
```
npm i @izzius94/express-request-validator
```

**Using yarn**
```
yarn add @izzius94/express-request-validator
```

## Usage
### Creating a new request
To create a new request validation class just create a class extending HttpRequest from the package

```typescript
import {HttpRequest} from '@izzius94/express-request-validator';

export default class :className extends HttpRequest {
    protected rules() {
        // Define here your rules
        return {
        }
    }
}
```

### Creating a new request using the cli command
To make things faster there is a cli command to agevoly create a new Validation class:

```
npx @izzius94/express-request-validator create <className>
```

Launching the command with the option `--help` will show you the helper
```
npx @izzius94/express-request-validator create --help

Positionals:
class  The name of the class of the request                [string] [required]

Options:
  --help     Show help                                                 [boolean]
  --version  Show version number                                       [boolean]
  --path     The path to the save the generated request validation file
       [default: "/home/izzius/projects/TS Framework/express-request-validator"]
  --force    Force overwrite of the file              [boolean] [default: false]
```
