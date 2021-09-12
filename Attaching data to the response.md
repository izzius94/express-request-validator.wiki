# Usage
To attach data to the response just use the the `attach` method
```typescript
protected attach() {
    return {
        my_value: "adding a new value"
    }
}
```
The object defined in the method will be accessibile in the phases of your request using `res.locals[className]`