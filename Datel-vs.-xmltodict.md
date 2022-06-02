`xmltodict` claims to follow [this spec](https://www.xml.com/pub/a/2006/05/31/converting-between-xml-and-json.html)

| Pattern| XML                         | JSON                                         | Access         |
|--------|-----------------------------|----------------------------------------------|----------------|
|1| `<e/>`                             | `"e": null`                                  | `o.e`          | 
|2| `<e>text</e>`                      | `"e": "text"`                                | `o.e`          |
|3| `<e name="value" />`               | `"e":{"@name": "value"}`                     | `o.e["@name"]` |
|4| `<e name="value">text</e>`         | `"e": { "@name": "value", "#text": "text" }` | `o.e["@name"] o.e["#text"]`
|5| `<e> <a>text</a> <b>text</b> </e>` | `"e": { "a": "text", "b": "text" }`          | `o.e.a o.e.b`
|6| `<e> <a>text</a> <a>text</a> </e>` | `"e": { "a": ["text", "text"] }`             | `o.e.a[0] o.e.a[1]`
|7| `<e> text <a>text</a> </e>`        | `"e": { "#text": "text", "a": "text" }`      | `o.e["#text"] o.e.a`
|`datel` | aims to have more consistent Access|  ||
| Pattern| XML                         | JSON                                         | Access         |
|--------|-----------------------------|----------------------------------------------|----------------|
|1| `<e/>`                             | `"e": [{"text()": ""}]`                                  | `o.e[0]["text()"]`          | 
|2| `<e>text</e>`                      | `"e": [{"text()": "text"}]`                                | `o.e[0]["text()"]`          |
|3| `<e name="value" />`               | `"e": [{"name": "value", "text()": ""}]`                     | `o.e[0]["name"]` |
|4| `<e name="value">text</e>`         | `"e": [{"name": "value", "text()": "text"}]` | `o.e[0]['name'] o.e[0]["text()"]`
|5| `<e> <a>text</a> <b>text</b> </e>` | `"e": [{"mix()": " <a>text</a> <b>text</b> "}], "a": [{"text()": "text"}], "b": [{"text()": "text"}]`          | `o.e[0].a[0]["text()"] o.e[0].b[0]["text()"]`
|6| `<e> <a>text</a> <a>text</a> </e>` | `"e": [{"mix()": " <a>text</a> <a>text</a> "}], "a": [{"text()": "text"}, {"text()": "text"}]`             | `o.e[0].a[0] o.e[0].a[1]`
|7| `<e> text <a>text</a> </e>`        | `"e": [{"mix()": " text <a>text</a> "}], "a": [{"text()": "text"}]`      | `n/a o.e[0].a`


