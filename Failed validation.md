# Failed validation
When a validation fail it will rise a ValidationExcpetion.
This exception extend the Error class built on nodejs adding the following attributes:
* code
* body

`code` will contain the http status code to send to the client, by default its value is 422, but you can overwrite it by settig the _code property in your request class.

`body` will contain the _body attribute of your request class. By default the it structured like this:
```json
{
    message: "Unprocessable entity",
    errors: {}
}
```
where errors is an object of `Validator.ValidationErrors` defined in `validatorjs`.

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