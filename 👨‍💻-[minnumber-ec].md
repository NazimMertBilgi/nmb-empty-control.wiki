If you want to specify a minimum number value in a [type=number] field, you need to add the corresponding field (input,textarea).

```
minnumber-ec="number"
```
### Example
```
<input type="number" required-ec="warning" minnumber-ec="10" />
```
In the code in the example, a minimum number of 10 or more is required. Otherwise, the button will not activate, and will warn you.