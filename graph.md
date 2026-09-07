<a id="top"></a>

# **Graph API and Sharing**

Reaching Meta's Graph API directly, and opening the share dialog on a link.

## Functions

Graph API and sharing functions.

* [fb_graph_request](graph#fb_graph_request)
* [fb_dialog](graph#fb_dialog)

## Constants

Graph API constants.

* [FacebookHttpMethod](graph#facebookhttpmethod)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_graph_request

Sends a request to Meta's [Graph API](https://developers.facebook.com/docs/graph-api) using
the current access token, and hands the raw response body back as a string. This is the general
escape hatch: anything Meta exposes over the Graph API and this extension does not wrap explicitly
can be reached through here.

The response is **not** parsed for you - it arrives exactly as Meta sent it, so run it through
`json_parse` yourself. Requires a live session (see [fb_login](login#fb_login)), and the endpoint you are
calling still has to be covered by a permission the session actually holds.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> fb_graph_request(graph_path, method, parameters, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|graph_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Graph API path, without a leading slash, e.g. `"me"` or<br>`"me/friends"`.|
|method|[FacebookHttpMethod](graph#facebookhttpmethod)|The HTTP method to use.|
|parameters|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [FacebookNamedValue](general#facebooknamedvalue)|The query parameters to send. Pass an empty<br>array for none.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes or fails.|

<br>

**Returns:**

> [FacebookError](general#facebookerror)

[FacebookError](general#facebookerror).Ok if the request was sent, NotInitialized
if the SDK is not up, NotLoggedIn if there is no live token, or InvalidArgument if `graph_path` is
empty. The callback does **not** fire when a value other than Ok is returned.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when Meta answers.

|Key|Type|Description|
|----|----|----|
|result|[FacebookResult](general#facebookresult)|The request outcome. On a Graph API error,<br>[FacebookResult](general#facebookresult).sdk_error_code carries Meta's own numeric error code.|
|response_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The raw response body. Only present on success.|

<br>

**Example:**

```gml
var _parameter = new FacebookNamedValue();
_parameter.name = "fields";
_parameter.string_value = "id,name,picture";
_parameter.number_value = 0;
_parameter.use_number = false;

var _error = fb_graph_request("me", FacebookHttpMethod.Get, [_parameter],
    function(_result, _response_text)
    {
        if (_result.success)
        {
            var _profile = json_parse(_response_text);
            show_debug_message("Facebook name: " + _profile.name);
        }
        else
        {
            show_debug_message("Graph request failed: " + (_result.error_message ?? "Unknown error."));
        }
    });

if (_error != FacebookError.Ok)
    show_debug_message("Graph request could not be started (error " + string(_error) + ").");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_dialog

Opens Meta's share dialog on a link, letting the user post it to their feed with whatever
comment they choose. If the Facebook app is installed the dialog opens there, otherwise it falls
back to a web dialog.

The user does **not** need to be logged in through [fb_login](login#fb_login) for this - Meta's share
dialog handles its own account. What the login state does change is the payload: Meta only returns
a post id when your app holds publish permissions, so `post_id` being `undefined` on success is the
normal case, not a failure.

Only one share can be in flight at a time - a second call while the first is still open returns
[FacebookError](general#facebookerror).ShareInProgress.
> [!NOTE]
>
>  Meta does not allow an app to pre-fill the message, the title or the image of a share. Only
> the link is yours to set; everything the post says comes from the user, or from the Open Graph tags
> on the page you linked to.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> fb_dialog(link_url, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|link_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL to share. Must include a scheme, e.g. `"https://example.com"`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the dialog closes.|

<br>

**Returns:**

> [FacebookError](general#facebookerror)

[FacebookError](general#facebookerror).Ok if the dialog was opened, or
NotInitialized / ActivityNull / InvalidArgument / ShareInProgress if it was rejected up front. The
callback does **not** fire when a value other than Ok is returned.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the user finishes with or dismisses the share dialog.

|Key|Type|Description|
|----|----|----|
|result|[FacebookResult](general#facebookresult)|The share outcome. A user who dismissed the dialog reports<br>`status` as [FacebookOperationStatus](general#facebookoperationstatus).Cancelled rather than as an error.|
|post_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The id of the created post. Only present when the app holds publish<br>permissions - a successful share with no post id is normal.|

<br>

**Example:**

```gml
var _error = fb_dialog("https://gamemaker.io", function(_result, _post_id)
{
    if (_result.success)
    {
        if (!is_undefined(_post_id))
            show_debug_message("Facebook post ID: " + _post_id);
        else
            show_debug_message("Facebook share completed.");
    }
    else if (_result.status == FacebookOperationStatus.Cancelled)
    {
        show_debug_message("Facebook share cancelled.");
    }
});

if (_error == FacebookError.ShareInProgress)
    show_debug_message("A Facebook share dialog is already open.");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookHttpMethod

The HTTP method used by [fb_graph_request](graph#fb_graph_request). Mirrors the three methods Meta's Graph
API accepts.

These constants are referenced by the following functions:

* [fb_graph_request](graph#fb_graph_request)

<br>

|Member|Description|
|----|----|
|`Get`|Read data.|
|`Post`|Create or update data.|
|`Delete`|Remove data.|

<br>


---
