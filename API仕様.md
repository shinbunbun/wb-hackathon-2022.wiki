# API仕様

## /check-image-label(POST)

- 画像認識してうつってる物のリストを返すAPI

### request(body)

```json
{
  "image": "base64 image..."
}
```

### response(body)

```json
{
  "labels": ["hoge", "huga" "piyo"],
  "imageUrl": "https://..."
}
```

## /memory(POST)

- 思い出の画像とラベルを紐づけるAPI

### request(body)

```json
{
  "imageUrl": "https://...",
  "label": "hoge"
}
```

### response


```json
{}
```

## /memory(GET)

- ラベルから思い出の画像を取得するAPI

### request(body)

```json
{
  "label": "hoge"
}
```

### response(body)

```json
{
  "imageUrls": [ "https://...", "https://...", ...]
}
```