The pipe character, `|` (under the delete key), can be used to chain programs together. Instead of the output going to the terminal, it goes to the next program instead.

For example, if your file `index.html` looked like:
```html
<html>
    <title>Index</title>
</html>
```

Then, typing:
```
cat index.html | grep html
```

results in:
```
<html>
</html>
```

and typing:
```
cat index.html | grep Index
```

results in:
```html
    <title>Index</title>
```