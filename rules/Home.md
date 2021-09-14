[[_TOC_]]

## Defining rules

To define your rules simply use the method `rules`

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

## Defining data to be validated
By default the validation process will use body of the request as data for the validation, but you can overwrite it via the method `data`

```typescript
import {HttpRequest} from '@izzius94/express-request-validator';

export default class MyRequest extends HttpRequest {
    protected rules() {
        return {
            email: 'required|email',
            Accept: 'string'
        }
    }
    
    // We set the data to be validated from both the body and the headers of the request
    protected data() {
        return {
            ...this._req.body,
            ...this._req.headers
        }
    }
}
```

## Nested Rules

Nested objects can also be validated. There are two ways to declare validation rules for nested objects. The first way is to declare the validation rules with a corresponding nested object structure that reflects the data. The second way is to declare validation rules with flattened key names.

[Previous](../Home) [Next](./Available rules)