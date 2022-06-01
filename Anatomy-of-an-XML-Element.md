```xml
<NCName attribute="value">
  <child>...</child>
</NCName>
```
parsed into a python `etree` element `el`
 * element name string = `'NCName'` (in python `el.tag`)
 * element attributes dict = `{'attribute': 'value'}` (`dict(el.attrib)` in python)
 * text between the end of the opening tag, and the start of the next element string = `'\n  '` (`el.text`)
 * element children ordered list of direct child elements `[]` (In python the element itself is an ordered list.  The idomatic test for children is `len(element)`, `for child in element:` loops through them)
 * tail text is after the end tag and before the next tag or the end of the document string.  A root element of a well formed XML document will not have a tail. (`el.tail`)