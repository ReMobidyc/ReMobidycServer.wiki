```
POST /api/register
{“user”:”tomo”,”model”:”sugar scape”,”progress”:0.0}
    → {“url”:”/runs/123455332”, "token":"0320"}
```

```
GET /runs/
    → [{“user”:”tomo”,”model”:”sugar scape”,”progress”:0.0}, 
          {“user”:”gael”,”model”:”copepod”,”progress”:0.68}]
```

```
GET /runs/123455332
    → {“user”:”tomo”,”model”:”sugar scape”,”progress”:0.0}
```

```
PUT /runs/123455332  {“user”:”tomo”,”model”:”sugar scape”,”progress”:0.82, "token":"0320"}
```

```
DELETE /runs/123455332 {"token":"0320"}
```