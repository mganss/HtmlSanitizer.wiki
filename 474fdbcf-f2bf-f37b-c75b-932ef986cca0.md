# HtmlSanitizer.GetSafeUri Method 
 

Tries to create a safe <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> object from a string.

**Namespace:**&nbsp;<a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
protected Uri GetSafeUri(
	string url
)
```

**VB**<br />
``` VB
Protected Function GetSafeUri ( 
	url As String
) As Uri
```

**C++**<br />
``` C++
protected:
Uri^ GetSafeUri(
	String^ url
)
```

**F#**<br />
``` F#
member GetSafeUri : 
        url : string -> Uri 

```


#### Parameters
&nbsp;<dl><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URL.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> object or null if no safe <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> can be created.

## See Also


#### Reference
<a href="101766e1-8878-ecb8-f399-7dfee32baa17">HtmlSanitizer Class</a><br /><a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS Namespace</a><br />