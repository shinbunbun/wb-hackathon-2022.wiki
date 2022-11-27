# API使用

## /register-memory(POST)

### request(body)

```json
{
  "image": "base64 image..."
}
```

### response(body)

```json
{}
```

## /get-memory(POST)

### request(body)

```json
{
  "image": "base64 image ..."
}
```

### response(body)

```json
[
  {
    "imageUrl": "https://..."
  },
  {
    "imageUrl": "https://..."
  }
  ...
]
```