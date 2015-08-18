# Miscellaneous

## Markdown

### Render a Markdown document in raw mode

```
POST /markdown/raw
```

#### Parameters

The raw API takes a Markdown document as plaintext(`text/plain`) and renders it as plain Markdown without a repository context.

#### Response

```
Status: 200 OK
Content-Type: text/html
```

```html
<p>Hello world gogits/gogs#1 <strong>cool</strong>, and #1!</p>
```
