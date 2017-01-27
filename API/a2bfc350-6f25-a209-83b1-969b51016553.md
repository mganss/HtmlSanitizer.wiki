# Ganss.XSS Namespace
 

\[Missing <summary> documentation for "N:Ganss.XSS"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="0602f497-33d7-1927-2b60-529b9bca7b47">HtmlFormatter</a></td><td>
HTML5 markup formatter. Identical to HtmlMarkupFormatter except for < and > which are encoded in attribute values.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="101766e1-8878-ecb8-f399-7dfee32baa17">HtmlSanitizer</a></td><td>
Cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="4ea0e117-c080-c190-4c2d-ffdfc2b53910">PostProcessNodeEventArgs</a></td><td>
Provides data for the <a href="d1d8327d-8574-3ecf-5e54-9568c91ebb56">PostProcessNode</a> event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="dcce1b86-a10b-15bf-50bf-13143a975d9d">RemovingAtRuleEventArgs</a></td><td>
Provides data for the <a href="9359f74a-b134-b8cc-183c-f10182c1e89f">RemovingAtRule</a> event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="1e0b514d-7d15-9eea-ee9e-18684f68b9ee">RemovingAttributeEventArgs</a></td><td>
Provides data for the <a href="dc48f843-f34a-2b2e-42fd-319e45ccbe9f">RemovingAttribute</a> event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="df8789cd-a6b7-daf6-5bfd-c5b40cba1685">RemovingCommentEventArgs</a></td><td>
Provides data for the <a href="1b1e6332-3841-4ead-9256-281d1fc8af5f">RemovingComment</a> event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="ff1ae470-4b77-789d-e0ea-1db228b243c1">RemovingStyleEventArgs</a></td><td>
Provides data for the <a href="0fd22a77-ee31-575a-bfd6-bd2c4ecfb48c">RemovingStyle</a> event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="bce67134-ea23-e97e-c397-66264d5d43d4">RemovingTagEventArgs</a></td><td>
Provides data for the <a href="dd8c09d1-aea7-0205-9331-788657bc5e58">RemovingTag</a> event.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="5fd5beed-144d-f72b-29fc-9e09ce7ab409">IHtmlSanitizer</a></td><td>
Enables an inheriting class to implement an HtmlSanitizer class, which cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="e0a431d5-6be8-bf0f-623c-3ae1e9524f3b">RemoveReason</a></td><td>
List of reasons why something was identified to get removed from the HTML</td></tr></table>&nbsp;
