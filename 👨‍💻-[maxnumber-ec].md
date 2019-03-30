If you want to specify a maximum number value in a [type=number] field, you need to add the corresponding field (input,textarea).

```
maxnumber-ec="number"
```
### Example
```
<input type="number" required-ec="warning" maxnumber-ec="50" />
```
The code in the example requires a maximum of 50 and six numbers. Otherwise, the button will not activate, and will warn you.
