
-------
xml:
```xml
b'<x>hey\n <f>field</f>\n <f n="2">field</f>\n &lt;g&gt;field &lt;/g&gt;\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "mix()": "hey\n <f>field</f>\n <f n=\"2\">field</f>\n &lt;g&gt;field &lt;/g&gt;\n"
        }
    ],
    "f": [
        {
            "text()": "field"
        },
        {
            "n": "2",
            "text()": "field"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "f": [
            "field",
            {
                "@n": "2",
                "#text": "field"
            }
        ],
        "#text": "hey\n \n \n <g>field </g>"
    }
}
```



-------
xml:
```xml
b'<x />'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "text()": ""
        }
    ]
}
```
xmltodict:
```json
{
    "x": null
}
```
-------
xml:
```xml
b'<x>\n\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "text()": "\n\n"
        }
    ]
}
```
xmltodict:
```json
{
    "x": null
}
```
-------
xml:
```xml
b'<x><f>field</f></x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "mix()": "<f>field</f>"
        }
    ],
    "f": [
        {
            "text()": "field"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "f": "field"
    }
}
```
-------
xml:
```xml
b'<x>\n <f>field</f>\n <f>field 2</f>\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "mix()": "\n <f>field</f>\n <f>field 2</f>\n"
        }
    ],
    "f": [
        {
            "text()": "field"
        },
        {
            "text()": "field 2"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "f": [
            "field",
            "field 2"
        ]
    }
}
```
-------
xml:
```xml
b'<x n="1">\n <f>field</f>\n <f f="f">field 2</f>\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "n": "1",
            "mix()": "\n <f>field</f>\n <f f=\"f\">field 2</f>\n"
        }
    ],
    "f": [
        {
            "text()": "field"
        },
        {
            "f": "f",
            "text()": "field 2"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "@n": "1",
        "f": [
            "field",
            {
                "@f": "f",
                "#text": "field 2"
            }
        ]
    }
}
```
-------
xml:
```xml
b'<x n="1">\n <f f="f">field</f>\n <f f="f">field 2</f>\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "n": "1",
            "mix()": "\n <f f=\"f\">field</f>\n <f f=\"f\">field 2</f>\n"
        }
    ],
    "f": [
        {
            "f": "f",
            "text()": "field"
        },
        {
            "f": "f",
            "text()": "field 2"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "@n": "1",
        "f": [
            {
                "@f": "f",
                "#text": "field"
            },
            {
                "@f": "f",
                "#text": "field 2"
            }
        ]
    }
}
```
-------
xml:
```xml
b'<x>\n <f>field</f>\n <g>field 2</g>\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "mix()": "\n <f>field</f>\n <g>field 2</g>\n"
        }
    ],
    "f": [
        {
            "text()": "field"
        }
    ],
    "g": [
        {
            "text()": "field 2"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "f": "field",
        "g": "field 2"
    }
}
````
-------
xml:
```xml
b'<x>\n <f>field</f>\n &lt;g&gt;field &lt;/g&gt;\n</x>'
```
datel (linearized solsource form):
```json
{
    "x": [
        {
            "mix()": "\n <f>field</f>\n &lt;g&gt;field &lt;/g&gt;\n"
        }
    ],
    "f": [
        {
            "text()": "field"
        }
    ]
}
```
xmltodict:
```json
{
    "x": {
        "f": "field",
        "#text": "<g>field </g>"
    }
}
```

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
