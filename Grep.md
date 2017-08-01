The `grep` tool is used to filter out a search item from an output. Usually, I use it like this:

Say your `index.html` looks like:
```html
<html>
    <title>Index</title>
</html>
```

and you ran:
```
cat index.html | grep Index
```

it will print out:
```
    <title>Index</title>
```

Do note that without any flags, `grep` is case-sensitive.  
So if you wrote (lowercase i in index):
```
cat index.html | grep index
```

then it will output nothing.

You can do an ignore case with the `-i` flag:
```
cat index.html | grep -i index
```

which outputs:
```
    <title>Index</title>
```