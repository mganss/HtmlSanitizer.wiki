# HtmlSanitizer.RemovingStyle Event
 

Occurs before a style is removed.

**Namespace:**&nbsp;<a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public event EventHandler<RemovingStyleEventArgs> RemovingStyle
```

**VB**<br />
``` VB
Public Event RemovingStyle As EventHandler(Of RemovingStyleEventArgs)
```

**C++**<br />
``` C++
public:
virtual  event EventHandler<RemovingStyleEventArgs^>^ RemovingStyle {
	void add (EventHandler<RemovingStyleEventArgs^>^ value);
	void remove (EventHandler<RemovingStyleEventArgs^>^ value);
}
```

**F#**<br />
``` F#
abstract RemovingStyle : IEvent<EventHandler<RemovingStyleEventArgs>,
    RemovingStyleEventArgs>
override RemovingStyle : IEvent<EventHandler<RemovingStyleEventArgs>,
    RemovingStyleEventArgs>
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="ff1ae470-4b77-789d-e0ea-1db228b243c1">RemovingStyleEventArgs</a>)

#### Implements
<a href="994a6a40-0e66-e917-a960-aba16883fb95">IHtmlSanitizer.RemovingStyle</a><br />

## See Also


#### Reference
<a href="101766e1-8878-ecb8-f399-7dfee32baa17">HtmlSanitizer Class</a><br /><a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS Namespace</a><br />