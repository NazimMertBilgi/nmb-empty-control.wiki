To change the default language (s) in this plug-in, you must specify on the page to use.

```
 <script src="empty.control.js"></script>
    <script>
        emptycontrol.settings({
            languageCode:"tr" // default "en"
        })
    </script>
```
Don't forget to fire the plug-in later.

```
 emptycontrol.fire();
```

## Language Dynamic Change

If you want to change the language code dynamically, the following code can generate ideas for you.

```
<select style="width:100px" onchange="emptycontrol.languageChange(this.value)">
        <option value="en">English</option>
        <option value="tr">Turkish</option>
        <option value="de">Deutsch</option>
        <option value="ru">Russian</option>
    </select>
```