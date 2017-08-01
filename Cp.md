The `cp` command is used to make a copy of a file or directory.

If your directory structure is:
```
.
├── css
│   └── style.css
├── index.html
└── js
    └── scripts.js
```

And you want to make a copy of `style.css` to a `custom.css`, type:

```
cp css/style.css css/custom.css
```

This results in:
```
.
├── css
│   ├── custom.css
│   └── style.css
├── index.html
└── js
    └── scripts.js
```

You can also copy directories, but you need to add the `-R` flag, which stands for recursive. It means it goes inside the contents of each directory and copies them too. For example,
```
cp -R js js2
```

results in

```
.
├── css
│   ├── custom.css
│   └── style.css
├── index.html
├── js
│   └── scripts.js
└── js2
    └── scripts.js
```
