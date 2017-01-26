<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [HtmlFormatter](#T-Ganss-XSS-HtmlFormatter 'Ganss.XSS.HtmlFormatter')
  - [Instance](#F-Ganss-XSS-HtmlFormatter-Instance 'Ganss.XSS.HtmlFormatter.Instance')
- [HtmlSanitizer](#T-Ganss-XSS-HtmlSanitizer 'Ganss.XSS.HtmlSanitizer')
  - [#ctor(allowedTags,allowedSchemes,allowedAttributes,uriAttributes,allowedCssProperties)](#M-Ganss-XSS-HtmlSanitizer-#ctor-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String}- 'Ganss.XSS.HtmlSanitizer.#ctor(System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String},System.Collections.Generic.IEnumerable{System.String})')
  - [DefaultAllowedAtRules](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAtRules 'Ganss.XSS.HtmlSanitizer.DefaultAllowedAtRules')
  - [DefaultAllowedAttributes](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAttributes 'Ganss.XSS.HtmlSanitizer.DefaultAllowedAttributes')
  - [DefaultAllowedCssProperties](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedCssProperties 'Ganss.XSS.HtmlSanitizer.DefaultAllowedCssProperties')
  - [DefaultAllowedSchemes](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedSchemes 'Ganss.XSS.HtmlSanitizer.DefaultAllowedSchemes')
  - [DefaultAllowedTags](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedTags 'Ganss.XSS.HtmlSanitizer.DefaultAllowedTags')
  - [DefaultDisallowedCssPropertyValue](#F-Ganss-XSS-HtmlSanitizer-DefaultDisallowedCssPropertyValue 'Ganss.XSS.HtmlSanitizer.DefaultDisallowedCssPropertyValue')
  - [DefaultUriAttributes](#F-Ganss-XSS-HtmlSanitizer-DefaultUriAttributes 'Ganss.XSS.HtmlSanitizer.DefaultUriAttributes')
  - [AllowDataAttributes](#P-Ganss-XSS-HtmlSanitizer-AllowDataAttributes 'Ganss.XSS.HtmlSanitizer.AllowDataAttributes')
  - [AllowedAtRules](#P-Ganss-XSS-HtmlSanitizer-AllowedAtRules 'Ganss.XSS.HtmlSanitizer.AllowedAtRules')
  - [AllowedAttributes](#P-Ganss-XSS-HtmlSanitizer-AllowedAttributes 'Ganss.XSS.HtmlSanitizer.AllowedAttributes')
  - [AllowedCssProperties](#P-Ganss-XSS-HtmlSanitizer-AllowedCssProperties 'Ganss.XSS.HtmlSanitizer.AllowedCssProperties')
  - [AllowedSchemes](#P-Ganss-XSS-HtmlSanitizer-AllowedSchemes 'Ganss.XSS.HtmlSanitizer.AllowedSchemes')
  - [AllowedTags](#P-Ganss-XSS-HtmlSanitizer-AllowedTags 'Ganss.XSS.HtmlSanitizer.AllowedTags')
  - [DefaultHtmlParserFactory](#P-Ganss-XSS-HtmlSanitizer-DefaultHtmlParserFactory 'Ganss.XSS.HtmlSanitizer.DefaultHtmlParserFactory')
  - [DefaultKeepChildNodes](#P-Ganss-XSS-HtmlSanitizer-DefaultKeepChildNodes 'Ganss.XSS.HtmlSanitizer.DefaultKeepChildNodes')
  - [DefaultOutputFormatter](#P-Ganss-XSS-HtmlSanitizer-DefaultOutputFormatter 'Ganss.XSS.HtmlSanitizer.DefaultOutputFormatter')
  - [DisallowCssPropertyValue](#P-Ganss-XSS-HtmlSanitizer-DisallowCssPropertyValue 'Ganss.XSS.HtmlSanitizer.DisallowCssPropertyValue')
  - [HtmlParserFactory](#P-Ganss-XSS-HtmlSanitizer-HtmlParserFactory 'Ganss.XSS.HtmlSanitizer.HtmlParserFactory')
  - [KeepChildNodes](#P-Ganss-XSS-HtmlSanitizer-KeepChildNodes 'Ganss.XSS.HtmlSanitizer.KeepChildNodes')
  - [OutputFormatter](#P-Ganss-XSS-HtmlSanitizer-OutputFormatter 'Ganss.XSS.HtmlSanitizer.OutputFormatter')
  - [UriAttributes](#P-Ganss-XSS-HtmlSanitizer-UriAttributes 'Ganss.XSS.HtmlSanitizer.UriAttributes')
  - [CreateParser()](#M-Ganss-XSS-HtmlSanitizer-CreateParser 'Ganss.XSS.HtmlSanitizer.CreateParser')
  - [DecodeCss(css)](#M-Ganss-XSS-HtmlSanitizer-DecodeCss-System-String- 'Ganss.XSS.HtmlSanitizer.DecodeCss(System.String)')
  - [DoPostProcess(dom,context)](#M-Ganss-XSS-HtmlSanitizer-DoPostProcess-AngleSharp-Dom-Html-IHtmlDocument,AngleSharp-Dom-IElement- 'Ganss.XSS.HtmlSanitizer.DoPostProcess(AngleSharp.Dom.Html.IHtmlDocument,AngleSharp.Dom.IElement)')
  - [GetAllNodes(dom)](#M-Ganss-XSS-HtmlSanitizer-GetAllNodes-AngleSharp-Dom-INode- 'Ganss.XSS.HtmlSanitizer.GetAllNodes(AngleSharp.Dom.INode)')
  - [GetSafeUri(url)](#M-Ganss-XSS-HtmlSanitizer-GetSafeUri-System-String- 'Ganss.XSS.HtmlSanitizer.GetSafeUri(System.String)')
  - [IsAllowedAttribute(attribute)](#M-Ganss-XSS-HtmlSanitizer-IsAllowedAttribute-AngleSharp-Dom-IAttr- 'Ganss.XSS.HtmlSanitizer.IsAllowedAttribute(AngleSharp.Dom.IAttr)')
  - [IsAllowedTag(tag)](#M-Ganss-XSS-HtmlSanitizer-IsAllowedTag-AngleSharp-Dom-IElement- 'Ganss.XSS.HtmlSanitizer.IsAllowedTag(AngleSharp.Dom.IElement)')
  - [IsUriAttribute(attribute)](#M-Ganss-XSS-HtmlSanitizer-IsUriAttribute-AngleSharp-Dom-IAttr- 'Ganss.XSS.HtmlSanitizer.IsUriAttribute(AngleSharp.Dom.IAttr)')
  - [OnPostProcessNode(e)](#M-Ganss-XSS-HtmlSanitizer-OnPostProcessNode-Ganss-XSS-PostProcessNodeEventArgs- 'Ganss.XSS.HtmlSanitizer.OnPostProcessNode(Ganss.XSS.PostProcessNodeEventArgs)')
  - [OnRemovingAtRule(e)](#M-Ganss-XSS-HtmlSanitizer-OnRemovingAtRule-Ganss-XSS-RemovingAtRuleEventArgs- 'Ganss.XSS.HtmlSanitizer.OnRemovingAtRule(Ganss.XSS.RemovingAtRuleEventArgs)')
  - [OnRemovingAttribute(e)](#M-Ganss-XSS-HtmlSanitizer-OnRemovingAttribute-Ganss-XSS-RemovingAttributeEventArgs- 'Ganss.XSS.HtmlSanitizer.OnRemovingAttribute(Ganss.XSS.RemovingAttributeEventArgs)')
  - [OnRemovingComment(e)](#M-Ganss-XSS-HtmlSanitizer-OnRemovingComment-Ganss-XSS-RemovingCommentEventArgs- 'Ganss.XSS.HtmlSanitizer.OnRemovingComment(Ganss.XSS.RemovingCommentEventArgs)')
  - [OnRemovingStyle(e)](#M-Ganss-XSS-HtmlSanitizer-OnRemovingStyle-Ganss-XSS-RemovingStyleEventArgs- 'Ganss.XSS.HtmlSanitizer.OnRemovingStyle(Ganss.XSS.RemovingStyleEventArgs)')
  - [OnRemovingTag(e)](#M-Ganss-XSS-HtmlSanitizer-OnRemovingTag-Ganss-XSS-RemovingTagEventArgs- 'Ganss.XSS.HtmlSanitizer.OnRemovingTag(Ganss.XSS.RemovingTagEventArgs)')
  - [RemoveAtRule(tag,rule)](#M-Ganss-XSS-HtmlSanitizer-RemoveAtRule-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssRule- 'Ganss.XSS.HtmlSanitizer.RemoveAtRule(AngleSharp.Dom.IElement,AngleSharp.Dom.Css.ICssRule)')
  - [RemoveAttribute(tag,attribute,reason)](#M-Ganss-XSS-HtmlSanitizer-RemoveAttribute-AngleSharp-Dom-IElement,AngleSharp-Dom-IAttr,Ganss-XSS-RemoveReason- 'Ganss.XSS.HtmlSanitizer.RemoveAttribute(AngleSharp.Dom.IElement,AngleSharp.Dom.IAttr,Ganss.XSS.RemoveReason)')
  - [RemoveComments(context)](#M-Ganss-XSS-HtmlSanitizer-RemoveComments-AngleSharp-Dom-IElement- 'Ganss.XSS.HtmlSanitizer.RemoveComments(AngleSharp.Dom.IElement)')
  - [RemoveStyle(tag,styles,style,reason)](#M-Ganss-XSS-HtmlSanitizer-RemoveStyle-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssStyleDeclaration,AngleSharp-Dom-Css-ICssProperty,Ganss-XSS-RemoveReason- 'Ganss.XSS.HtmlSanitizer.RemoveStyle(AngleSharp.Dom.IElement,AngleSharp.Dom.Css.ICssStyleDeclaration,AngleSharp.Dom.Css.ICssProperty,Ganss.XSS.RemoveReason)')
  - [RemoveTag(tag,reason)](#M-Ganss-XSS-HtmlSanitizer-RemoveTag-AngleSharp-Dom-IElement,Ganss-XSS-RemoveReason- 'Ganss.XSS.HtmlSanitizer.RemoveTag(AngleSharp.Dom.IElement,Ganss.XSS.RemoveReason)')
  - [Sanitize(html,baseUrl,outputFormatter)](#M-Ganss-XSS-HtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter- 'Ganss.XSS.HtmlSanitizer.Sanitize(System.String,System.String,AngleSharp.IMarkupFormatter)')
  - [SanitizeDocument(html,baseUrl,outputFormatter)](#M-Ganss-XSS-HtmlSanitizer-SanitizeDocument-System-String,System-String,AngleSharp-IMarkupFormatter- 'Ganss.XSS.HtmlSanitizer.SanitizeDocument(System.String,System.String,AngleSharp.IMarkupFormatter)')
  - [SanitizeStyle(element,baseUrl)](#M-Ganss-XSS-HtmlSanitizer-SanitizeStyle-AngleSharp-Dom-Html-IHtmlElement,System-String- 'Ganss.XSS.HtmlSanitizer.SanitizeStyle(AngleSharp.Dom.Html.IHtmlElement,System.String)')
  - [SanitizeUrl(url,baseUrl)](#M-Ganss-XSS-HtmlSanitizer-SanitizeUrl-System-String,System-String- 'Ganss.XSS.HtmlSanitizer.SanitizeUrl(System.String,System.String)')
- [IHtmlSanitizer](#T-Ganss-XSS-IHtmlSanitizer 'Ganss.XSS.IHtmlSanitizer')
  - [AllowDataAttributes](#P-Ganss-XSS-IHtmlSanitizer-AllowDataAttributes 'Ganss.XSS.IHtmlSanitizer.AllowDataAttributes')
  - [AllowedAttributes](#P-Ganss-XSS-IHtmlSanitizer-AllowedAttributes 'Ganss.XSS.IHtmlSanitizer.AllowedAttributes')
  - [AllowedCssProperties](#P-Ganss-XSS-IHtmlSanitizer-AllowedCssProperties 'Ganss.XSS.IHtmlSanitizer.AllowedCssProperties')
  - [AllowedSchemes](#P-Ganss-XSS-IHtmlSanitizer-AllowedSchemes 'Ganss.XSS.IHtmlSanitizer.AllowedSchemes')
  - [AllowedTags](#P-Ganss-XSS-IHtmlSanitizer-AllowedTags 'Ganss.XSS.IHtmlSanitizer.AllowedTags')
  - [DisallowCssPropertyValue](#P-Ganss-XSS-IHtmlSanitizer-DisallowCssPropertyValue 'Ganss.XSS.IHtmlSanitizer.DisallowCssPropertyValue')
  - [UriAttributes](#P-Ganss-XSS-IHtmlSanitizer-UriAttributes 'Ganss.XSS.IHtmlSanitizer.UriAttributes')
  - [Sanitize(html,baseUrl,outputFormatter)](#M-Ganss-XSS-IHtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter- 'Ganss.XSS.IHtmlSanitizer.Sanitize(System.String,System.String,AngleSharp.IMarkupFormatter)')
- [PostProcessNodeEventArgs](#T-Ganss-XSS-PostProcessNodeEventArgs 'Ganss.XSS.PostProcessNodeEventArgs')
  - [#ctor()](#M-Ganss-XSS-PostProcessNodeEventArgs-#ctor 'Ganss.XSS.PostProcessNodeEventArgs.#ctor')
  - [Document](#P-Ganss-XSS-PostProcessNodeEventArgs-Document 'Ganss.XSS.PostProcessNodeEventArgs.Document')
  - [Node](#P-Ganss-XSS-PostProcessNodeEventArgs-Node 'Ganss.XSS.PostProcessNodeEventArgs.Node')
  - [ReplacementNodes](#P-Ganss-XSS-PostProcessNodeEventArgs-ReplacementNodes 'Ganss.XSS.PostProcessNodeEventArgs.ReplacementNodes')
- [RemoveReason](#T-Ganss-XSS-RemoveReason 'Ganss.XSS.RemoveReason')
  - [NotAllowedAttribute](#F-Ganss-XSS-RemoveReason-NotAllowedAttribute 'Ganss.XSS.RemoveReason.NotAllowedAttribute')
  - [NotAllowedStyle](#F-Ganss-XSS-RemoveReason-NotAllowedStyle 'Ganss.XSS.RemoveReason.NotAllowedStyle')
  - [NotAllowedTag](#F-Ganss-XSS-RemoveReason-NotAllowedTag 'Ganss.XSS.RemoveReason.NotAllowedTag')
  - [NotAllowedUrlValue](#F-Ganss-XSS-RemoveReason-NotAllowedUrlValue 'Ganss.XSS.RemoveReason.NotAllowedUrlValue')
  - [NotAllowedValue](#F-Ganss-XSS-RemoveReason-NotAllowedValue 'Ganss.XSS.RemoveReason.NotAllowedValue')
- [RemovingAtRuleEventArgs](#T-Ganss-XSS-RemovingAtRuleEventArgs 'Ganss.XSS.RemovingAtRuleEventArgs')
  - [Rule](#P-Ganss-XSS-RemovingAtRuleEventArgs-Rule 'Ganss.XSS.RemovingAtRuleEventArgs.Rule')
  - [Tag](#P-Ganss-XSS-RemovingAtRuleEventArgs-Tag 'Ganss.XSS.RemovingAtRuleEventArgs.Tag')
- [RemovingAttributeEventArgs](#T-Ganss-XSS-RemovingAttributeEventArgs 'Ganss.XSS.RemovingAttributeEventArgs')
  - [Attribute](#P-Ganss-XSS-RemovingAttributeEventArgs-Attribute 'Ganss.XSS.RemovingAttributeEventArgs.Attribute')
  - [Reason](#P-Ganss-XSS-RemovingAttributeEventArgs-Reason 'Ganss.XSS.RemovingAttributeEventArgs.Reason')
  - [Tag](#P-Ganss-XSS-RemovingAttributeEventArgs-Tag 'Ganss.XSS.RemovingAttributeEventArgs.Tag')
- [RemovingCommentEventArgs](#T-Ganss-XSS-RemovingCommentEventArgs 'Ganss.XSS.RemovingCommentEventArgs')
  - [Comment](#P-Ganss-XSS-RemovingCommentEventArgs-Comment 'Ganss.XSS.RemovingCommentEventArgs.Comment')
- [RemovingStyleEventArgs](#T-Ganss-XSS-RemovingStyleEventArgs 'Ganss.XSS.RemovingStyleEventArgs')
  - [Reason](#P-Ganss-XSS-RemovingStyleEventArgs-Reason 'Ganss.XSS.RemovingStyleEventArgs.Reason')
  - [Style](#P-Ganss-XSS-RemovingStyleEventArgs-Style 'Ganss.XSS.RemovingStyleEventArgs.Style')
  - [Tag](#P-Ganss-XSS-RemovingStyleEventArgs-Tag 'Ganss.XSS.RemovingStyleEventArgs.Tag')
- [RemovingTagEventArgs](#T-Ganss-XSS-RemovingTagEventArgs 'Ganss.XSS.RemovingTagEventArgs')
  - [Reason](#P-Ganss-XSS-RemovingTagEventArgs-Reason 'Ganss.XSS.RemovingTagEventArgs.Reason')
  - [Tag](#P-Ganss-XSS-RemovingTagEventArgs-Tag 'Ganss.XSS.RemovingTagEventArgs.Tag')

<a name='assembly'></a>
# HtmlSanitizer [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Ganss-XSS-HtmlFormatter'></a>
## HtmlFormatter [#](#T-Ganss-XSS-HtmlFormatter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

HTML5 markup formatter. Identical to [HtmlMarkupFormatter](#T-AngleSharp-Html-HtmlMarkupFormatter 'AngleSharp.Html.HtmlMarkupFormatter') except for < and > which are encoded in attribute values.

<a name='F-Ganss-XSS-HtmlFormatter-Instance'></a>
### Instance `constants` [#](#F-Ganss-XSS-HtmlFormatter-Instance 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

An instance of [HtmlFormatter](#T-Ganss-XSS-HtmlFormatter 'Ganss.XSS.HtmlFormatter').

<a name='T-Ganss-XSS-HtmlSanitizer'></a>
## HtmlSanitizer [#](#T-Ganss-XSS-HtmlSanitizer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Cleans HTML documents and fragments from constructs that can lead to .

##### Example

```
<![CDATA[
            var sanitizer = new HtmlSanitizer();
            var html = @"<script>alert('xss')</script><div onload=""alert('xss')"" style=""background-color: test"">Test<img src=""test.gif"" style=""background-image: url(javascript:alert('xss')); margin: 10px""></div>";
            var sanitized = sanitizer.Sanitize(html, "http://www.example.com");
            // -> "<div style="background-color: test">Test<img style="margin: 10px" src="http://www.example.com/test.gif"></div>"
            ]]>
```

##### Remarks

XSS attacks can occur at several levels within an HTML document or fragment:

The HtmlSanitizer class addresses all of these possible attack vectors by using a sophisticated HTML parser ().

In order to facilitate different use cases, HtmlSanitizer can be customized at the levels mentioned above:

<a name='M-Ganss-XSS-HtmlSanitizer-#ctor-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String}-'></a>
### #ctor(allowedTags,allowedSchemes,allowedAttributes,uriAttributes,allowedCssProperties) `constructor` [#](#M-Ganss-XSS-HtmlSanitizer-#ctor-System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String},System-Collections-Generic-IEnumerable{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initializes a new instance of the [HtmlSanitizer](#T-Ganss-XSS-HtmlSanitizer 'Ganss.XSS.HtmlSanitizer') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| allowedTags | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The allowed tag names such as "a" and "div". When `null`, uses [DefaultAllowedTags](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedTags 'Ganss.XSS.HtmlSanitizer.DefaultAllowedTags') |
| allowedSchemes | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The allowed HTTP schemes such as "http" and "https". When `null`, uses [DefaultAllowedSchemes](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedSchemes 'Ganss.XSS.HtmlSanitizer.DefaultAllowedSchemes') |
| allowedAttributes | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The allowed HTML attributes such as "href" and "alt". When `null`, uses [DefaultAllowedAttributes](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAttributes 'Ganss.XSS.HtmlSanitizer.DefaultAllowedAttributes') |
| uriAttributes | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | the HTML attributes that can contain a URI such as "href". When `null`, uses [DefaultUriAttributes](#F-Ganss-XSS-HtmlSanitizer-DefaultUriAttributes 'Ganss.XSS.HtmlSanitizer.DefaultUriAttributes') |
| allowedCssProperties | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | the allowed CSS properties such as "font" and "margin". When `null`, uses [DefaultAllowedCssProperties](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedCssProperties 'Ganss.XSS.HtmlSanitizer.DefaultAllowedCssProperties') |

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAtRules'></a>
### DefaultAllowedAtRules `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAtRules 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default allowed CSS at-rules.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAttributes'></a>
### DefaultAllowedAttributes `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default allowed HTML attributes.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultAllowedCssProperties'></a>
### DefaultAllowedCssProperties `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedCssProperties 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default allowed CSS properties.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultAllowedSchemes'></a>
### DefaultAllowedSchemes `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedSchemes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default allowed URI schemes.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultAllowedTags'></a>
### DefaultAllowedTags `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultAllowedTags 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default allowed HTML tag names.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultDisallowedCssPropertyValue'></a>
### DefaultDisallowedCssPropertyValue `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultDisallowedCssPropertyValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default regex for disallowed CSS property values.

<a name='F-Ganss-XSS-HtmlSanitizer-DefaultUriAttributes'></a>
### DefaultUriAttributes `constants` [#](#F-Ganss-XSS-HtmlSanitizer-DefaultUriAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The default URI attributes.

<a name='P-Ganss-XSS-HtmlSanitizer-AllowDataAttributes'></a>
### AllowDataAttributes `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowDataAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Allow all HTML5 data attributes; the attributes prefixed with data-

<a name='P-Ganss-XSS-HtmlSanitizer-AllowedAtRules'></a>
### AllowedAtRules `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowedAtRules 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed CSS at-rules such as "@media" and "@font-face".

<a name='P-Ganss-XSS-HtmlSanitizer-AllowedAttributes'></a>
### AllowedAttributes `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowedAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTML attributes such as "href" and "alt".

<a name='P-Ganss-XSS-HtmlSanitizer-AllowedCssProperties'></a>
### AllowedCssProperties `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowedCssProperties 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed CSS properties such as "font" and "margin".

<a name='P-Ganss-XSS-HtmlSanitizer-AllowedSchemes'></a>
### AllowedSchemes `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowedSchemes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTTP schemes such as "http" and "https".

<a name='P-Ganss-XSS-HtmlSanitizer-AllowedTags'></a>
### AllowedTags `property` [#](#P-Ganss-XSS-HtmlSanitizer-AllowedTags 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTML tag names such as "a" and "div".

<a name='P-Ganss-XSS-HtmlSanitizer-DefaultHtmlParserFactory'></a>
### DefaultHtmlParserFactory `property` [#](#P-Ganss-XSS-HtmlSanitizer-DefaultHtmlParserFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the default [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') object that creates the parser used for parsing the input.

<a name='P-Ganss-XSS-HtmlSanitizer-DefaultKeepChildNodes'></a>
### DefaultKeepChildNodes `property` [#](#P-Ganss-XSS-HtmlSanitizer-DefaultKeepChildNodes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the default value indicating whether to keep child nodes of elements that are removed. Default is false.

<a name='P-Ganss-XSS-HtmlSanitizer-DefaultOutputFormatter'></a>
### DefaultOutputFormatter `property` [#](#P-Ganss-XSS-HtmlSanitizer-DefaultOutputFormatter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the default [IMarkupFormatter](#T-AngleSharp-IMarkupFormatter 'AngleSharp.IMarkupFormatter') object used for generating output. Default is [Instance](#F-Ganss-XSS-HtmlFormatter-Instance 'Ganss.XSS.HtmlFormatter.Instance').

<a name='P-Ganss-XSS-HtmlSanitizer-DisallowCssPropertyValue'></a>
### DisallowCssPropertyValue `property` [#](#P-Ganss-XSS-HtmlSanitizer-DisallowCssPropertyValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets a regex that must not match for legal CSS property values.

<a name='P-Ganss-XSS-HtmlSanitizer-HtmlParserFactory'></a>
### HtmlParserFactory `property` [#](#P-Ganss-XSS-HtmlSanitizer-HtmlParserFactory 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') object the creates the parser used for parsing the input.

<a name='P-Ganss-XSS-HtmlSanitizer-KeepChildNodes'></a>
### KeepChildNodes `property` [#](#P-Ganss-XSS-HtmlSanitizer-KeepChildNodes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets a value indicating whether to keep child nodes of elements that are removed. Default is [DefaultKeepChildNodes](#P-Ganss-XSS-HtmlSanitizer-DefaultKeepChildNodes 'Ganss.XSS.HtmlSanitizer.DefaultKeepChildNodes').

<a name='P-Ganss-XSS-HtmlSanitizer-OutputFormatter'></a>
### OutputFormatter `property` [#](#P-Ganss-XSS-HtmlSanitizer-OutputFormatter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the [IMarkupFormatter](#T-AngleSharp-IMarkupFormatter 'AngleSharp.IMarkupFormatter') object used for generating output. Default is [DefaultOutputFormatter](#P-Ganss-XSS-HtmlSanitizer-DefaultOutputFormatter 'Ganss.XSS.HtmlSanitizer.DefaultOutputFormatter').

<a name='P-Ganss-XSS-HtmlSanitizer-UriAttributes'></a>
### UriAttributes `property` [#](#P-Ganss-XSS-HtmlSanitizer-UriAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the HTML attributes that can contain a URI such as "href".

<a name='M-Ganss-XSS-HtmlSanitizer-CreateParser'></a>
### CreateParser() `method` [#](#M-Ganss-XSS-HtmlSanitizer-CreateParser 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creeates an instance of [HtmlParser](#T-AngleSharp-Parser-Html-HtmlParser 'AngleSharp.Parser.Html.HtmlParser').

##### Returns

An instance of [HtmlParser](#T-AngleSharp-Parser-Html-HtmlParser 'AngleSharp.Parser.Html.HtmlParser').

##### Parameters

This method has no parameters.

<a name='M-Ganss-XSS-HtmlSanitizer-DecodeCss-System-String-'></a>
### DecodeCss(css) `method` [#](#M-Ganss-XSS-HtmlSanitizer-DecodeCss-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decodes CSS unicode escapes and removes comments.

##### Returns

The decoded CSS string.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| css | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The CSS string. |

<a name='M-Ganss-XSS-HtmlSanitizer-DoPostProcess-AngleSharp-Dom-Html-IHtmlDocument,AngleSharp-Dom-IElement-'></a>
### DoPostProcess(dom,context) `method` [#](#M-Ganss-XSS-HtmlSanitizer-DoPostProcess-AngleSharp-Dom-Html-IHtmlDocument,AngleSharp-Dom-IElement- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Performs post processing on all nodes in the document.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dom | [AngleSharp.Dom.Html.IHtmlDocument](#T-AngleSharp-Dom-Html-IHtmlDocument 'AngleSharp.Dom.Html.IHtmlDocument') | The HTML document. |
| context | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | The element within which to post process all nodes. |

<a name='M-Ganss-XSS-HtmlSanitizer-GetAllNodes-AngleSharp-Dom-INode-'></a>
### GetAllNodes(dom) `method` [#](#M-Ganss-XSS-HtmlSanitizer-GetAllNodes-AngleSharp-Dom-INode- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Return all nested subnodes of a node.

##### Returns

All nested subnodes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dom | [AngleSharp.Dom.INode](#T-AngleSharp-Dom-INode 'AngleSharp.Dom.INode') | The root node. |

<a name='M-Ganss-XSS-HtmlSanitizer-GetSafeUri-System-String-'></a>
### GetSafeUri(url) `method` [#](#M-Ganss-XSS-HtmlSanitizer-GetSafeUri-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to create a safe [Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') object from a string.

##### Returns

The [Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') object or null if no safe [Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') can be created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URL. |

<a name='M-Ganss-XSS-HtmlSanitizer-IsAllowedAttribute-AngleSharp-Dom-IAttr-'></a>
### IsAllowedAttribute(attribute) `method` [#](#M-Ganss-XSS-HtmlSanitizer-IsAllowedAttribute-AngleSharp-Dom-IAttr- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines whether the specified attribute is allowed.

##### Returns

`true` if the attribute is allowed; otherwise, `false`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attribute | [AngleSharp.Dom.IAttr](#T-AngleSharp-Dom-IAttr 'AngleSharp.Dom.IAttr') | The attribute. |

<a name='M-Ganss-XSS-HtmlSanitizer-IsAllowedTag-AngleSharp-Dom-IElement-'></a>
### IsAllowedTag(tag) `method` [#](#M-Ganss-XSS-HtmlSanitizer-IsAllowedTag-AngleSharp-Dom-IElement- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines whether the specified tag is allowed.

##### Returns

`true` if the tag is allowed; otherwise, `false`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | The tag. |

<a name='M-Ganss-XSS-HtmlSanitizer-IsUriAttribute-AngleSharp-Dom-IAttr-'></a>
### IsUriAttribute(attribute) `method` [#](#M-Ganss-XSS-HtmlSanitizer-IsUriAttribute-AngleSharp-Dom-IAttr- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines whether the specified attribute can contain a URI.

##### Returns

`true` if the attribute can contain a URI; otherwise, `false`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attribute | [AngleSharp.Dom.IAttr](#T-AngleSharp-Dom-IAttr 'AngleSharp.Dom.IAttr') | The attribute. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnPostProcessNode-Ganss-XSS-PostProcessNodeEventArgs-'></a>
### OnPostProcessNode(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnPostProcessNode-Ganss-XSS-PostProcessNodeEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-PostProcessNode 'PostProcessNode') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.PostProcessNodeEventArgs](#T-Ganss-XSS-PostProcessNodeEventArgs 'Ganss.XSS.PostProcessNodeEventArgs') | The [PostProcessNodeEventArgs](#T-Ganss-XSS-PostProcessNodeEventArgs 'Ganss.XSS.PostProcessNodeEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnRemovingAtRule-Ganss-XSS-RemovingAtRuleEventArgs-'></a>
### OnRemovingAtRule(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnRemovingAtRule-Ganss-XSS-RemovingAtRuleEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-RemovingAtRule 'RemovingAtRule') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.RemovingAtRuleEventArgs](#T-Ganss-XSS-RemovingAtRuleEventArgs 'Ganss.XSS.RemovingAtRuleEventArgs') | The [RemovingAtRuleEventArgs](#T-Ganss-XSS-RemovingAtRuleEventArgs 'Ganss.XSS.RemovingAtRuleEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnRemovingAttribute-Ganss-XSS-RemovingAttributeEventArgs-'></a>
### OnRemovingAttribute(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnRemovingAttribute-Ganss-XSS-RemovingAttributeEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-RemovingAttribute 'RemovingAttribute') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.RemovingAttributeEventArgs](#T-Ganss-XSS-RemovingAttributeEventArgs 'Ganss.XSS.RemovingAttributeEventArgs') | The [RemovingAttributeEventArgs](#T-Ganss-XSS-RemovingAttributeEventArgs 'Ganss.XSS.RemovingAttributeEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnRemovingComment-Ganss-XSS-RemovingCommentEventArgs-'></a>
### OnRemovingComment(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnRemovingComment-Ganss-XSS-RemovingCommentEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-RemovingComment 'RemovingComment') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.RemovingCommentEventArgs](#T-Ganss-XSS-RemovingCommentEventArgs 'Ganss.XSS.RemovingCommentEventArgs') | The [RemovingCommentEventArgs](#T-Ganss-XSS-RemovingCommentEventArgs 'Ganss.XSS.RemovingCommentEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnRemovingStyle-Ganss-XSS-RemovingStyleEventArgs-'></a>
### OnRemovingStyle(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnRemovingStyle-Ganss-XSS-RemovingStyleEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-RemovingStyle 'RemovingStyle') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.RemovingStyleEventArgs](#T-Ganss-XSS-RemovingStyleEventArgs 'Ganss.XSS.RemovingStyleEventArgs') | The [RemovingStyleEventArgs](#T-Ganss-XSS-RemovingStyleEventArgs 'Ganss.XSS.RemovingStyleEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-OnRemovingTag-Ganss-XSS-RemovingTagEventArgs-'></a>
### OnRemovingTag(e) `method` [#](#M-Ganss-XSS-HtmlSanitizer-OnRemovingTag-Ganss-XSS-RemovingTagEventArgs- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises the [](#E-RemovingTag 'RemovingTag') event.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Ganss.XSS.RemovingTagEventArgs](#T-Ganss-XSS-RemovingTagEventArgs 'Ganss.XSS.RemovingTagEventArgs') | The [RemovingTagEventArgs](#T-Ganss-XSS-RemovingTagEventArgs 'Ganss.XSS.RemovingTagEventArgs') instance containing the event data. |

<a name='M-Ganss-XSS-HtmlSanitizer-RemoveAtRule-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssRule-'></a>
### RemoveAtRule(tag,rule) `method` [#](#M-Ganss-XSS-HtmlSanitizer-RemoveAtRule-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssRule- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes an at-rule from the document.

##### Returns

true, if the rule can be removed; false, otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | Tag the style belongs to |
| rule | [AngleSharp.Dom.Css.ICssRule](#T-AngleSharp-Dom-Css-ICssRule 'AngleSharp.Dom.Css.ICssRule') | Rule to be removed |

<a name='M-Ganss-XSS-HtmlSanitizer-RemoveAttribute-AngleSharp-Dom-IElement,AngleSharp-Dom-IAttr,Ganss-XSS-RemoveReason-'></a>
### RemoveAttribute(tag,attribute,reason) `method` [#](#M-Ganss-XSS-HtmlSanitizer-RemoveAttribute-AngleSharp-Dom-IElement,AngleSharp-Dom-IAttr,Ganss-XSS-RemoveReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes an attribute from the document.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | Tag the attribute belongs to |
| attribute | [AngleSharp.Dom.IAttr](#T-AngleSharp-Dom-IAttr 'AngleSharp.Dom.IAttr') | Attribute to be removed |
| reason | [Ganss.XSS.RemoveReason](#T-Ganss-XSS-RemoveReason 'Ganss.XSS.RemoveReason') | Reason for removal |

<a name='M-Ganss-XSS-HtmlSanitizer-RemoveComments-AngleSharp-Dom-IElement-'></a>
### RemoveComments(context) `method` [#](#M-Ganss-XSS-HtmlSanitizer-RemoveComments-AngleSharp-Dom-IElement- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes all comment nodes from a list of nodes.

##### Returns

`true` if any comments were removed; otherwise, `false`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | The element within which to remove comments. |

<a name='M-Ganss-XSS-HtmlSanitizer-RemoveStyle-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssStyleDeclaration,AngleSharp-Dom-Css-ICssProperty,Ganss-XSS-RemoveReason-'></a>
### RemoveStyle(tag,styles,style,reason) `method` [#](#M-Ganss-XSS-HtmlSanitizer-RemoveStyle-AngleSharp-Dom-IElement,AngleSharp-Dom-Css-ICssStyleDeclaration,AngleSharp-Dom-Css-ICssProperty,Ganss-XSS-RemoveReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a style from the document.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | Tag the style belongs to |
| styles | [AngleSharp.Dom.Css.ICssStyleDeclaration](#T-AngleSharp-Dom-Css-ICssStyleDeclaration 'AngleSharp.Dom.Css.ICssStyleDeclaration') | Style rule that contains the style to be removed |
| style | [AngleSharp.Dom.Css.ICssProperty](#T-AngleSharp-Dom-Css-ICssProperty 'AngleSharp.Dom.Css.ICssProperty') | Style to be removed |
| reason | [Ganss.XSS.RemoveReason](#T-Ganss-XSS-RemoveReason 'Ganss.XSS.RemoveReason') | Reason for removal |

<a name='M-Ganss-XSS-HtmlSanitizer-RemoveTag-AngleSharp-Dom-IElement,Ganss-XSS-RemoveReason-'></a>
### RemoveTag(tag,reason) `method` [#](#M-Ganss-XSS-HtmlSanitizer-RemoveTag-AngleSharp-Dom-IElement,Ganss-XSS-RemoveReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes a tag from the document.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [AngleSharp.Dom.IElement](#T-AngleSharp-Dom-IElement 'AngleSharp.Dom.IElement') | Tag to be removed |
| reason | [Ganss.XSS.RemoveReason](#T-Ganss-XSS-RemoveReason 'Ganss.XSS.RemoveReason') | Reason for removal |

<a name='M-Ganss-XSS-HtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter-'></a>
### Sanitize(html,baseUrl,outputFormatter) `method` [#](#M-Ganss-XSS-HtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitizes the specified HTML body fragment. If a document is given, only the body part will be returned.

##### Returns

The sanitized HTML body fragment.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The HTML body fragment to sanitize. |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL relative URLs are resolved against. No resolution if empty. |
| outputFormatter | [AngleSharp.IMarkupFormatter](#T-AngleSharp-IMarkupFormatter 'AngleSharp.IMarkupFormatter') | The formatter used to render the DOM. Using the [OutputFormatter](#P-Ganss-XSS-HtmlSanitizer-OutputFormatter 'Ganss.XSS.HtmlSanitizer.OutputFormatter') if null. |

<a name='M-Ganss-XSS-HtmlSanitizer-SanitizeDocument-System-String,System-String,AngleSharp-IMarkupFormatter-'></a>
### SanitizeDocument(html,baseUrl,outputFormatter) `method` [#](#M-Ganss-XSS-HtmlSanitizer-SanitizeDocument-System-String,System-String,AngleSharp-IMarkupFormatter- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitizes the specified HTML document. Even if only a fragment is given, a whole document will be returned.

##### Returns

The sanitized HTML document.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The HTML document to sanitize. |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL relative URLs are resolved against. No resolution if empty. |
| outputFormatter | [AngleSharp.IMarkupFormatter](#T-AngleSharp-IMarkupFormatter 'AngleSharp.IMarkupFormatter') | The formatter used to render the DOM. Using the [OutputFormatter](#P-Ganss-XSS-HtmlSanitizer-OutputFormatter 'Ganss.XSS.HtmlSanitizer.OutputFormatter') if null. |

<a name='M-Ganss-XSS-HtmlSanitizer-SanitizeStyle-AngleSharp-Dom-Html-IHtmlElement,System-String-'></a>
### SanitizeStyle(element,baseUrl) `method` [#](#M-Ganss-XSS-HtmlSanitizer-SanitizeStyle-AngleSharp-Dom-Html-IHtmlElement,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitizes the style.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [AngleSharp.Dom.Html.IHtmlElement](#T-AngleSharp-Dom-Html-IHtmlElement 'AngleSharp.Dom.Html.IHtmlElement') | The element. |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL. |

<a name='M-Ganss-XSS-HtmlSanitizer-SanitizeUrl-System-String,System-String-'></a>
### SanitizeUrl(url,baseUrl) `method` [#](#M-Ganss-XSS-HtmlSanitizer-SanitizeUrl-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitizes a URL.

##### Returns

The sanitized URL or null if no safe URL can be created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The URL. |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL relative URLs are resolved against (empty or null for no resolution). |

<a name='T-Ganss-XSS-IHtmlSanitizer'></a>
## IHtmlSanitizer [#](#T-Ganss-XSS-IHtmlSanitizer 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Enables an inheriting class to implement an HtmlSanitizer class, which cleans HTML documents and fragments from constructs that can lead to .

<a name='P-Ganss-XSS-IHtmlSanitizer-AllowDataAttributes'></a>
### AllowDataAttributes `property` [#](#P-Ganss-XSS-IHtmlSanitizer-AllowDataAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Allow all HTML5 data attributes; the attributes prefixed with data-

<a name='P-Ganss-XSS-IHtmlSanitizer-AllowedAttributes'></a>
### AllowedAttributes `property` [#](#P-Ganss-XSS-IHtmlSanitizer-AllowedAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTML attributes such as "href" and "alt".

<a name='P-Ganss-XSS-IHtmlSanitizer-AllowedCssProperties'></a>
### AllowedCssProperties `property` [#](#P-Ganss-XSS-IHtmlSanitizer-AllowedCssProperties 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed CSS properties such as "font" and "margin".

<a name='P-Ganss-XSS-IHtmlSanitizer-AllowedSchemes'></a>
### AllowedSchemes `property` [#](#P-Ganss-XSS-IHtmlSanitizer-AllowedSchemes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTTP schemes such as "http" and "https".

<a name='P-Ganss-XSS-IHtmlSanitizer-AllowedTags'></a>
### AllowedTags `property` [#](#P-Ganss-XSS-IHtmlSanitizer-AllowedTags 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the allowed HTML tag names such as "a" and "div".

<a name='P-Ganss-XSS-IHtmlSanitizer-DisallowCssPropertyValue'></a>
### DisallowCssPropertyValue `property` [#](#P-Ganss-XSS-IHtmlSanitizer-DisallowCssPropertyValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets a regex that must not match for legal CSS property values.

<a name='P-Ganss-XSS-IHtmlSanitizer-UriAttributes'></a>
### UriAttributes `property` [#](#P-Ganss-XSS-IHtmlSanitizer-UriAttributes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the HTML attributes that can contain a URI such as "href".

<a name='M-Ganss-XSS-IHtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter-'></a>
### Sanitize(html,baseUrl,outputFormatter) `method` [#](#M-Ganss-XSS-IHtmlSanitizer-Sanitize-System-String,System-String,AngleSharp-IMarkupFormatter- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sanitizes the specified HTML.

##### Returns

The sanitized HTML.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The HTML to sanitize. |
| baseUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base URL relative URLs are resolved against. No resolution if empty. |
| outputFormatter | [AngleSharp.IMarkupFormatter](#T-AngleSharp-IMarkupFormatter 'AngleSharp.IMarkupFormatter') | The formatter used to render the DOM. Using the default formatter if null. |

<a name='T-Ganss-XSS-PostProcessNodeEventArgs'></a>
## PostProcessNodeEventArgs [#](#T-Ganss-XSS-PostProcessNodeEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-PostProcessNode 'Ganss.XSS.HtmlSanitizer.PostProcessNode') event.

<a name='M-Ganss-XSS-PostProcessNodeEventArgs-#ctor'></a>
### #ctor() `constructor` [#](#M-Ganss-XSS-PostProcessNodeEventArgs-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initializes a new instance of the [PostProcessNodeEventArgs](#T-Ganss-XSS-PostProcessNodeEventArgs 'Ganss.XSS.PostProcessNodeEventArgs') class.

##### Parameters

This constructor has no parameters.

<a name='P-Ganss-XSS-PostProcessNodeEventArgs-Document'></a>
### Document `property` [#](#P-Ganss-XSS-PostProcessNodeEventArgs-Document 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the document.

<a name='P-Ganss-XSS-PostProcessNodeEventArgs-Node'></a>
### Node `property` [#](#P-Ganss-XSS-PostProcessNodeEventArgs-Node 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the DOM node to be processed.

<a name='P-Ganss-XSS-PostProcessNodeEventArgs-ReplacementNodes'></a>
### ReplacementNodes `property` [#](#P-Ganss-XSS-PostProcessNodeEventArgs-ReplacementNodes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the replacement nodes. Leave empty if no replacement should occur.

<a name='T-Ganss-XSS-RemoveReason'></a>
## RemoveReason [#](#T-Ganss-XSS-RemoveReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

List of reasons why something was identified to get removed from the HTML

<a name='F-Ganss-XSS-RemoveReason-NotAllowedAttribute'></a>
### NotAllowedAttribute `constants` [#](#F-Ganss-XSS-RemoveReason-NotAllowedAttribute 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Attribute is not allowed

<a name='F-Ganss-XSS-RemoveReason-NotAllowedStyle'></a>
### NotAllowedStyle `constants` [#](#F-Ganss-XSS-RemoveReason-NotAllowedStyle 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Style is not allowed

<a name='F-Ganss-XSS-RemoveReason-NotAllowedTag'></a>
### NotAllowedTag `constants` [#](#F-Ganss-XSS-RemoveReason-NotAllowedTag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tag is not allowed

<a name='F-Ganss-XSS-RemoveReason-NotAllowedUrlValue'></a>
### NotAllowedUrlValue `constants` [#](#F-Ganss-XSS-RemoveReason-NotAllowedUrlValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value is a non-allowed or harmful url

<a name='F-Ganss-XSS-RemoveReason-NotAllowedValue'></a>
### NotAllowedValue `constants` [#](#F-Ganss-XSS-RemoveReason-NotAllowedValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value is not allowed or harmful

<a name='T-Ganss-XSS-RemovingAtRuleEventArgs'></a>
## RemovingAtRuleEventArgs [#](#T-Ganss-XSS-RemovingAtRuleEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-RemovingAtRule 'Ganss.XSS.HtmlSanitizer.RemovingAtRule') event.

<a name='P-Ganss-XSS-RemovingAtRuleEventArgs-Rule'></a>
### Rule `property` [#](#P-Ganss-XSS-RemovingAtRuleEventArgs-Rule 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the rule to be removed.

<a name='P-Ganss-XSS-RemovingAtRuleEventArgs-Tag'></a>
### Tag `property` [#](#P-Ganss-XSS-RemovingAtRuleEventArgs-Tag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the tag containing the at-rule to be removed.

<a name='T-Ganss-XSS-RemovingAttributeEventArgs'></a>
## RemovingAttributeEventArgs [#](#T-Ganss-XSS-RemovingAttributeEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-RemovingAttribute 'Ganss.XSS.HtmlSanitizer.RemovingAttribute') event.

<a name='P-Ganss-XSS-RemovingAttributeEventArgs-Attribute'></a>
### Attribute `property` [#](#P-Ganss-XSS-RemovingAttributeEventArgs-Attribute 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the attribute to be removed.

<a name='P-Ganss-XSS-RemovingAttributeEventArgs-Reason'></a>
### Reason `property` [#](#P-Ganss-XSS-RemovingAttributeEventArgs-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the reason why the attribute will be removed

<a name='P-Ganss-XSS-RemovingAttributeEventArgs-Tag'></a>
### Tag `property` [#](#P-Ganss-XSS-RemovingAttributeEventArgs-Tag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the tag containing the attribute to be removed.

<a name='T-Ganss-XSS-RemovingCommentEventArgs'></a>
## RemovingCommentEventArgs [#](#T-Ganss-XSS-RemovingCommentEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-RemovingComment 'Ganss.XSS.HtmlSanitizer.RemovingComment') event.

<a name='P-Ganss-XSS-RemovingCommentEventArgs-Comment'></a>
### Comment `property` [#](#P-Ganss-XSS-RemovingCommentEventArgs-Comment 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the comment node to be removed.

<a name='T-Ganss-XSS-RemovingStyleEventArgs'></a>
## RemovingStyleEventArgs [#](#T-Ganss-XSS-RemovingStyleEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-RemovingStyle 'Ganss.XSS.HtmlSanitizer.RemovingStyle') event.

<a name='P-Ganss-XSS-RemovingStyleEventArgs-Reason'></a>
### Reason `property` [#](#P-Ganss-XSS-RemovingStyleEventArgs-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the reason why the style will be removed

<a name='P-Ganss-XSS-RemovingStyleEventArgs-Style'></a>
### Style `property` [#](#P-Ganss-XSS-RemovingStyleEventArgs-Style 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the style to be removed.

<a name='P-Ganss-XSS-RemovingStyleEventArgs-Tag'></a>
### Tag `property` [#](#P-Ganss-XSS-RemovingStyleEventArgs-Tag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the tag containing the style to be removed.

<a name='T-Ganss-XSS-RemovingTagEventArgs'></a>
## RemovingTagEventArgs [#](#T-Ganss-XSS-RemovingTagEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Ganss.XSS

##### Summary

Provides data for the [](#E-Ganss-XSS-HtmlSanitizer-RemovingTag 'Ganss.XSS.HtmlSanitizer.RemovingTag') event.

<a name='P-Ganss-XSS-RemovingTagEventArgs-Reason'></a>
### Reason `property` [#](#P-Ganss-XSS-RemovingTagEventArgs-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the reason why the tag will be removed

<a name='P-Ganss-XSS-RemovingTagEventArgs-Tag'></a>
### Tag `property` [#](#P-Ganss-XSS-RemovingTagEventArgs-Tag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets or sets the tag to be removed.
