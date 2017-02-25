# RemovingCommentEventArgs Class
 

Provides data for the <a href="1b1e6332-3841-4ead-9256-281d1fc8af5f">RemovingComment</a> event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">System.ComponentModel.CancelEventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ganss.XSS.RemovingCommentEventArgs<br />
**Namespace:**&nbsp;<a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS</a><br />**Assembly:**&nbsp;HtmlSanitizer (in HtmlSanitizer.dll) Version: 3.0.0.0

## Syntax

**C#**<br />
``` C#
public class RemovingCommentEventArgs : CancelEventArgs
```

**VB**<br />
``` VB
Public Class RemovingCommentEventArgs
	Inherits CancelEventArgs
```

**C++**<br />
``` C++
public ref class RemovingCommentEventArgs : public CancelEventArgs
```

**F#**<br />
``` F#
type RemovingCommentEventArgs =  
    class
        inherit CancelEventArgs
    end
```

The RemovingCommentEventArgs type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="a64a1feb-0e6f-96cd-f194-2cfaf8c244a0">RemovingCommentEventArgs</a></td><td>
Initializes a new instance of the RemovingCommentEventArgs class</td></tr></table>&nbsp;
<a href="#removingcommenteventargs-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e1bcat2e" target="_blank">Cancel</a></td><td>
Gets or sets a value indicating whether the event should be canceled.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="95152cb1-7be9-9b88-5420-f7604438f354">Comment</a></td><td>
Gets or sets the comment node to be removed.</td></tr></table>&nbsp;
<a href="#removingcommenteventargs-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#removingcommenteventargs-class">Back to Top</a>

## See Also


#### Reference
<a href="a2bfc350-6f25-a209-83b1-969b51016553">Ganss.XSS Namespace</a><br />