The `cd` command stands for 'change directory'. Use it to navigate up/down a directory structure.

For example, your directory looks like:

```
.
├── css
│   └── style.css
├── index.html
└── js
    └── scripts.js
```

where you see two folders called `css` and `js` and a file called `index.html`. To navigate to the `css` folder, type

```
cd css
```

To navigate to the `js` folder, type

```
cd ../js
```

To navigate up to the top-level folder, type

```
cd ..
```

The top root directory of your mac is `/`.

So if you type:
```
cd /
```
you will end up in the top root directory. This is like the `C:/` directory in windows. 

You can navigate further down into directories by prefixing the child directory with a slash. E.g.
```
cd ~/Desktop/web/css
```

