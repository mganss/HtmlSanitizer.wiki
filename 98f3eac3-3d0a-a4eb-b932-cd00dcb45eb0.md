# IHtmlSanitizer.RemovingTag Event
 

Occurs before a tag is removed.

**Namespace:**&nbsp;<a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
event EventHandler<RemovingTagEventArgs> RemovingTag
```

**VB**<br />
``` VB
Event RemovingTag As EventHandler(Of RemovingTagEventArgs)
```

**C++**<br />
``` C++
 event EventHandler<RemovingTagEventArgs^>^ RemovingTag {
	void add (EventHandler<RemovingTagEventArgs^>^ value);
	void remove (EventHandler<RemovingTagEventArgs^>^ value);
}
```

**F#**<br />
``` F#
abstract RemovingTag : IEvent<EventHandler<RemovingTagEventArgs>,
    RemovingTagEventArgs>

```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="bce67134-ea23-e97e-c397-66264d5d43d4">RemovingTagEventArgs</a>)

## See Also


#### Reference
<a href="5fd5beed-144d-f72b-29fc-9e09ce7ab409">IHtmlSanitizer Interface</a><br /><a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS Namespace</a><br />