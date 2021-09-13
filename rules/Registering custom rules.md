## Registering custom rules
To register your own custom rules use the attribute `_asyncs`.
name is the name of your rule, fn is the function used to run the validation, message is the defualt error message.


```typescript
import {HttpRequest} from '@izzius94/express-request-validator';

export default class Password extends HttpRequest {
    protected readonly _async = [{
        name: 'check_user',
        fn: (value, args, attribute, passes) {
            User.find({email: value}).then(user => {
                if (user) {
                    passes()
                } else {
                    passes(false)
                }
            })
        },
        message: 'User not found'
    }];
    
    protected rules() {
        return {
            email: 'required|email|check_user'
        }
    }
}
```

[Previous](./Available rules) [Next](../Failed validation)