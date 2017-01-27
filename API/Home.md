# Ganss.XSS Namespace
 

\[Missing <summary> documentation for "N:Ganss.XSS"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_HtmlFormatter">HtmlFormatter</a></td><td>
HTML5 markup formatter. Identical to HtmlMarkupFormatter except for < and > which are encoded in attribute values.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")![Code example](wiki/media/CodeExample.png "Code example")</td><td><a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer</a></td><td>
Cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_PostProcessNodeEventArgs">PostProcessNodeEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_PostProcessNode">PostProcessNode</a> event.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_RemovingAtRuleEventArgs">RemovingAtRuleEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_RemovingAtRule">RemovingAtRule</a> event.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_RemovingAttributeEventArgs">RemovingAttributeEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_RemovingAttribute">RemovingAttribute</a> event.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_RemovingCommentEventArgs">RemovingCommentEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_RemovingComment">RemovingComment</a> event.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_RemovingStyleEventArgs">RemovingStyleEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_RemovingStyle">RemovingStyle</a> event.</td></tr><tr><td>![Public class](wiki/media/pubclass.gif "Public class")</td><td><a href="T_Ganss_XSS_RemovingTagEventArgs">RemovingTagEventArgs</a></td><td>
Provides data for the <a href="E_Ganss_XSS_HtmlSanitizer_RemovingTag">RemovingTag</a> event.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](wiki/media/pubinterface.gif "Public interface")</td><td><a href="T_Ganss_XSS_IHtmlSanitizer">IHtmlSanitizer</a></td><td>
Enables an inheriting class to implement an HtmlSanitizer class, which cleans HTML documents and fragments from constructs that can lead to <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">XSS attacks</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](wiki/media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Ganss_XSS_RemoveReason">RemoveReason</a></td><td>
List of reasons why something was identified to get removed from the HTML</td></tr></table>&nbsp;
