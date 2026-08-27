<a id="top"></a>

# **General**

Initialization, session state, and the shared result types every other module's callbacks
use.

## Functions

Initialization and session state.

* [fb_initialize](general#fb_initialize)
* [fb_ready](general#fb_ready)
* [fb_status](general#fb_status)
* [fb_is_logged_in](general#fb_is_logged_in)
* [fb_user_id](general#fb_user_id)
* [fb_access_token](general#fb_access_token)
* [fb_logout](general#fb_logout)
* [fb_reset_pending](general#fb_reset_pending)

## Structs

Shared data types used across every module.

* [FacebookResult](general#facebookresult)
* [FacebookNamedValue](general#facebooknamedvalue)

## Constants

Session state and the synchronous error codes.

* [FacebookLoginStatus](general#facebookloginstatus)
* [FacebookOperationStatus](general#facebookoperationstatus)
* [FacebookError](general#facebookerror)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_initialize

Initializes Meta's Facebook SDK using the **App ID**, **Display Name** and **Client Token**
you filled into the extension's options (see [Extension Options](extension_options)). Call this once, before any
other function in this extension - everything else fails with
[FacebookError](general#facebookerror).NotInitialized until it has completed successfully.

Calling it again once the SDK is already up is safe: the callback fires immediately with a success
result and nothing is re-initialized.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> fb_initialize(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once initialization completes or fails.|

<br>

**Returns:**

> [FacebookError](general#facebookerror)

[FacebookError](general#facebookerror).Ok if the request was accepted, or
[FacebookError](general#facebookerror).ActivityNull if the game's activity is not available yet. The callback
does **not** fire when a value other than Ok is returned.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the SDK finishes starting up (or fails to). This callback takes a single
argument - there is no payload.

|Key|Type|Description|
|----|----|----|
|result|[FacebookResult](general#facebookresult)|The initialization outcome. A failure here usually means the<br>App ID or Client Token option was left empty.|

<br>

**Example:**

```gml
var _error = fb_initialize(function(_result)
{
    if (_result.success)
        show_debug_message("Facebook SDK initialized.");
    else
        show_debug_message("Facebook initialization failed: " + (_result.error_message ?? "Unknown error."));
});

if (_error != FacebookError.Ok)
    show_debug_message("Facebook initialization rejected: " + string(_error));
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_ready

Returns whether [fb_initialize](general#fb_initialize) has completed successfully and the SDK is ready to
take calls. This is about the SDK, not about the user - see [fb_is_logged_in](general#fb_is_logged_in) for that.

<br>

**Syntax:**

> ```gml
> fb_ready()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` once the SDK is initialized, `false` otherwise.

<br>

**Example:**

```gml
if (!fb_ready())
{
    show_debug_message("Facebook SDK is not initialized yet.");
    exit;
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_status

Returns the current login status as a [FacebookLoginStatus](general#facebookloginstatus) value. Unlike
[fb_is_logged_in](general#fb_is_logged_in), this also tells you whether a login is currently *in flight*, which is
what you want if you are guarding a login button against a double tap.

The status is reconciled against the live access token every time you read it: a session that has
expired or been revoked outside the game reports Idle rather than staying Authorised.

<br>

**Syntax:**

> ```gml
> fb_status()
> ```

<br>

**Returns:**

> [FacebookLoginStatus](general#facebookloginstatus)

The current login status.

<br>

**Example:**

```gml
if (fb_status() == FacebookLoginStatus.Processing)
{
    show_debug_message("A Facebook login request is already running.");
    exit;
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_is_logged_in

Returns whether there is a live, unexpired Facebook access token for the current user. This
is the check to make before [fb_graph_request](graph#fb_graph_request) or [fb_refresh_access_token](login#fb_refresh_access_token).

<br>

**Syntax:**

> ```gml
> fb_is_logged_in()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if a user is logged in with an active token, `false` otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_user_id

Returns the Facebook user ID of the currently logged-in user. This is an **app-scoped** ID -
the same person has a different ID in each app, so it is only meaningful to your own app and your
own backend.

<br>

**Syntax:**

> ```gml
> fb_user_id()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The app-scoped user ID, or an empty string if no user is logged in.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_access_token

Returns the raw access token string for the current session, for cases where your own backend
needs to verify the user against Meta's servers.
> [!WARNING]
>
>  An access token is a credential. Never log it, never display it, and only ever send it
> over HTTPS to a server you control.

<br>

**Syntax:**

> ```gml
> fb_access_token()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The access token, or an empty string if no user is logged in.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_logout

Clears the current access token and logs the user out of Facebook within this app. It does
not sign them out of the Facebook app or of their browser.

A login that is still in flight is deliberately left alone - its callback still fires normally, and
[fb_status](general#fb_status) keeps reporting Processing until it does. Use [fb_reset_pending](general#fb_reset_pending) if
you need to abandon it instead.

<br>

**Syntax:**

> ```gml
> fb_logout()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_reset_pending

Abandons any login or share request that is still waiting on the user, immediately firing
each held callback with a [FacebookResult](general#facebookresult) whose `status` is
[FacebookOperationStatus](general#facebookoperationstatus).Cancelled and whose payload argument is `undefined`.

This is a recovery hatch, not part of the normal flow. It exists for the case where the user
dismissed Meta's login or share screen in a way the SDK never reported back, leaving
[fb_login](login#fb_login) or [fb_dialog](graph#fb_dialog) rejecting every later call with LoginInProgress or
ShareInProgress.
> [!NOTE]
>
>  This does not log the user out and does not close anything on screen - it only releases the
> callbacks this extension is holding.

<br>

**Syntax:**

> ```gml
> fb_reset_pending()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookLoginStatus

The state of the current login session, as reported by [fb_status](general#fb_status).
Extension-owned - Meta's SDK exposes the access token rather than a status value.

These constants are referenced by the following functions:

* [fb_status](general#fb_status)

<br>

|Member|Description|
|----|----|
|`Idle`|No login is in progress and no user is logged in.|
|`Processing`|A [fb_login](login#fb_login) request is currently waiting on the user.|
|`Failed`|The last login or token refresh attempt failed.|
|`Authorised`|A user is logged in with a live access token.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookOperationStatus

The named outcome carried by [FacebookResult](general#facebookresult).status. Extension-owned - Meta models
these three outcomes as three separate callback methods rather than as a value.

These constants are referenced by the following structs:

* [FacebookResult](general#facebookresult)

<br>

|Member|Description|
|----|----|
|`Success`|The operation completed successfully.|
|`Cancelled`|The user dismissed the login or share screen. Not an error, and<br>[FacebookResult](general#facebookresult).error_message is absent in this case.|
|`Error`|The operation failed. See [FacebookResult](general#facebookresult).error_message.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookError

Extension-defined codes returned **synchronously** by every function that can reject a call
before it reaches Meta's SDK. These are not Meta error codes - a failure that came back from Meta
arrives asynchronously in [FacebookResult](general#facebookresult) instead.

When one of these is returned (anything other than Ok), the callback you passed is **never
called**, so this return value is the only place a pre-flight failure is reported.

These constants are referenced by the following functions:

* [fb_initialize](general#fb_initialize)
* [fb_set_event_data_usage_limited](settings#fb_set_event_data_usage_limited)
* [fb_login](login#fb_login)
* [fb_refresh_access_token](login#fb_refresh_access_token)
* [fb_graph_request](graph#fb_graph_request)
* [fb_dialog](graph#fb_dialog)

<br>

|Member|Description|
|----|----|
|`Ok`|The call was accepted.|
|`NotInitialized`|[fb_initialize](general#fb_initialize) has not completed successfully yet.|
|`ActivityNull`|The game's activity/view is not available yet (too early in the app lifecycle).|
|`NotLoggedIn`|The call needs a live access token and there is none - log in first with<br>[fb_login](login#fb_login).|
|`InvalidArgument`|An argument was empty or malformed (an empty Graph path, a link URL with no<br>scheme).|
|`LoginInProgress`|A [fb_login](login#fb_login) request is already waiting on the user. Wait for its<br>callback, or abandon it with [fb_reset_pending](general#fb_reset_pending).|
|`ShareInProgress`|A [fb_dialog](graph#fb_dialog) request is already waiting on the user. Wait for<br>its callback, or abandon it with [fb_reset_pending](general#fb_reset_pending).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookNamedValue

A single name/value pair, used wherever Meta's SDK takes an arbitrary string-keyed parameter:
[fb_graph_request](graph#fb_graph_request) query parameters, and the custom parameters of
[fb_send_custom_event](app_events#fb_send_custom_event) and [fb_send_purchase](app_events#fb_send_purchase).

The struct carries both a string and a number slot, and `use_number` selects which one is actually
sent - the unused slot is ignored. This is a generated extension record, so it is created with an
empty constructor and every field is assigned afterwards.

This struct is referenced by the following functions:

* [fb_send_custom_event](app_events#fb_send_custom_event)
* [fb_send_purchase](app_events#fb_send_purchase)
* [fb_graph_request](graph#fb_graph_request)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The parameter name. A pair with an empty name is skipped.|
|string_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to send when `use_number` is `false`.|
|number_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to send when `use_number` is `true`.|
|use_number|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to send `number_value` (`true`) or `string_value` (`false`).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookResult

The uniform outcome record delivered as the **first** argument of every asynchronous callback
in this extension. Check `success` before trusting anything else in the callback - the optional
payload argument that follows it is only meaningful on success.

`error_message` and `sdk_error_code` are both absent on success, and `error_message` is also absent
when the user simply cancelled (`status` is [FacebookOperationStatus](general#facebookoperationstatus).Cancelled).
`sdk_error_code` carries Meta's own numeric error code verbatim, and only appears when the failure
came back from Meta's SDK - a call this extension rejected before ever reaching Meta reports itself
through the synchronous [FacebookError](general#facebookerror) return value instead, and never fires a callback
at all.

This struct is referenced by the following functions:

* [fb_initialize](general#fb_initialize)
* [fb_login](login#fb_login)
* [fb_refresh_access_token](login#fb_refresh_access_token)
* [fb_graph_request](graph#fb_graph_request)
* [fb_dialog](graph#fb_dialog)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded.|
|status|[FacebookOperationStatus](general#facebookoperationstatus)|The named outcome - succeeded, cancelled by the user,<br>or failed.|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Meta's own error message. Only present on failure, and not on a<br>user cancellation.|
|sdk_error_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Meta's raw error code. Only present when the failure came from<br>Meta's SDK (for example a Graph API error number).|

<br>


---
