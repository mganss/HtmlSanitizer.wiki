# HtmlSanitizer Properties
 

The <a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowDataAttributes">AllowDataAttributes</a></td><td>
Allow all HTML5 data attributes; the attributes prefixed with data-</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedAtRules">AllowedAtRules</a></td><td>
Gets or sets the allowed CSS at-rules such as "@media" and "@font-face".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedAttributes">AllowedAttributes</a></td><td>
Gets or sets the allowed HTML attributes such as "href" and "alt".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedCssProperties">AllowedCssProperties</a></td><td>
Gets or sets the allowed CSS properties such as "font" and "margin".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedSchemes">AllowedSchemes</a></td><td>
Gets or sets the allowed HTTP schemes such as "http" and "https".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_AllowedTags">AllowedTags</a></td><td>
Gets or sets the allowed HTML tag names such as "a" and "div".</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultHtmlParserFactory">DefaultHtmlParserFactory</a></td><td>
Gets or sets the default <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> object that creates the parser used for parsing the input.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultKeepChildNodes">DefaultKeepChildNodes</a></td><td>
Gets or sets the default value indicating whether to keep child nodes of elements that are removed. Default is false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DefaultOutputFormatter">DefaultOutputFormatter</a></td><td>
Gets or sets the default IMarkupFormatter object used for generating output. Default is <a href="F_Ganss_XSS_HtmlFormatter_Instance">Instance</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_DisallowCssPropertyValue">DisallowCssPropertyValue</a></td><td>
Gets or sets a regex that must not match for legal CSS property values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_HtmlParserFactory">HtmlParserFactory</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> object the creates the parser used for parsing the input.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_KeepChildNodes">KeepChildNodes</a></td><td>
Gets or sets a value indicating whether to keep child nodes of elements that are removed. Default is <a href="P_Ganss_XSS_HtmlSanitizer_DefaultKeepChildNodes">DefaultKeepChildNodes</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_OutputFormatter">OutputFormatter</a></td><td>
Gets or sets the IMarkupFormatter object used for generating output. Default is <a href="P_Ganss_XSS_HtmlSanitizer_DefaultOutputFormatter">DefaultOutputFormatter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ganss_XSS_HtmlSanitizer_UriAttributes">UriAttributes</a></td><td>
Gets or sets the HTML attributes that can contain a URI such as "href".</td></tr></table>&nbsp;
<a href="#htmlsanitizer-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Ganss_XSS_HtmlSanitizer">HtmlSanitizer Class</a><br /><a href="N_Ganss_XSS">Ganss.XSS Namespace</a><br />