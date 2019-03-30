To change the default language (s) in this plug-in, you must specify on the page to use.

```
 <script src="input.empty.control.js"></script>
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