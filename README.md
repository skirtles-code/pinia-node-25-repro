A reproduction of an error that occurs with Pinia and Node 25.

```bash
npm install
node index.js
```

This will work fine in earlier versions of Node, but from version 25 onwards it will throw an error:

```
TypeError: localStorage.getItem is not a function
    at getTimelineLayersStateFromStorage (/tmp/pinia-node-25-repro/node_modules/@vue/devtools-kit/dist/index.cjs:2364:30)
```

The underlying problem is in `@vue/devtools-kit` and was fixed in 8.0.3, but Pinia uses version 7.

See <https://github.com/vuejs/devtools/issues/977>.
