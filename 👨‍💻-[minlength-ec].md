If you want to specify a minimum character value in a [type=text] field, you need to add the corresponding field (input,textarea).

```
minlength-ec="number"
```
### Example
```
<input type="text" required-ec="warning" minlength-ec="10" />
```
The code in the example requires at least 10 characters or more. Otherwise, the button is not activated and will warn you.
