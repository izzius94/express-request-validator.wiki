# Usage
To attach data to the response just use the the `attach` method
```typescript
export default class Password extends HttpRequest {
    protected rules() {
        return {
            password: ['required', 'string', 'confirmed']
        }
    }
    
    protected attach() {
        return {
            my_value: "adding a new value"
        }
    }
}
```
The object defined in the method will be accessibile in the phases of your request using `res.locals[className]` where class name is the name of your Request class.

Example:

```typescript
function(req, res, next) {
    res.json({
        "message": "Sending data attached to the response",
        "data": res.locals.Password
    })
}
```
The client will recieve this JSON:
```json
{
    "message": "Sending data attached to the response",
    "data": {
        "my_value": "adding a new value"
    }
}
```

[Previous](./Failed validation)