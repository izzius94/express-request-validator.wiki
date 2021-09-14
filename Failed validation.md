# Failed validation
When a validation fail it will rise a `ValidationException`.
This exception extend the `Error` class built on nodejs adding the following attributes:
* code
* body

This exception is raised throgh the method fail passing the _code and _body attributes of your request class.

`_code` will contain the http status code to send to the client, by default its value is 422.

`body` will contain body to send to the client. By default the it structured like this:
```json
{
    message: "Unprocessable entity",
    errors: {}
}
```

`errors` is automatically populated with the errors is an `Validator.ValidationErrors` object recieved from `validatorjs`.

### Handling the exception in the express application
In express you can set a custom error Handler to set the status code e the body of the response to match those of the `ValidationException`.

Example:
```typescript
function errorHandler(err, req, res, next) {
    if (err instanceof ValidationExcpetion) {
        res.status(err.code).json(err.body);
    } else {
        res.status(500).json({
            message: "Something went wrong"
        });
    }
}
```

[Previous](./rules/Registering custom rules) [Next](./Attaching data to the response)