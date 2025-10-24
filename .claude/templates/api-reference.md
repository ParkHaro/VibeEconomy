---
id: api-unique-id
title:
  en: "API Name"
  ko: "API 이름"
category: api
tags: [api, reference]
version: 1.0.0
created: YYYY-MM-DD
updated: YYYY-MM-DD
linked_docs: []
translations:
  en: docs/en/api/api-name.md
  ko: docs/ko/api/api-name.md
---

# API Name

## Endpoint

```
METHOD /api/endpoint
```

## Description

Brief description of what this API endpoint does.

## Request

### Headers

```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer {token}"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| param1 | string | Yes | Description |
| param2 | number | No | Description |

### Request Body

```json
{
  "field1": "value",
  "field2": 123
}
```

## Response

### Success Response (200 OK)

```json
{
  "status": "success",
  "data": {}
}
```

### Error Responses

#### 400 Bad Request

```json
{
  "status": "error",
  "message": "Error description"
}
```

#### 401 Unauthorized

```json
{
  "status": "error",
  "message": "Authentication required"
}
```

## Examples

### cURL

```bash
curl -X METHOD \
  https://api.example.com/endpoint \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -d '{
    "field1": "value"
  }'
```

### JavaScript

```javascript
const response = await fetch('https://api.example.com/endpoint', {
  method: 'METHOD',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: JSON.stringify({
    field1: 'value'
  })
});
```

## Notes

Additional notes and considerations.

---

**Last Updated:** YYYY-MM-DD
**Version:** 1.0.0
