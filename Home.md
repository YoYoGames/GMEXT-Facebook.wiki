<a id="top"></a>

# **Home**

This is the Facebook extension, which contains various functionality for Facebook, including sign in.

The sign-in functionality is supported on all platforms. Other functionality may not be available on all platforms.

> Important
>
>  Some functions of this extension take a parameter of type [DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm). However, extension functions currently cannot accept DS list references. To fix this you can wrap the list in a function call to [real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Variable_Functions/real.htm).

## Guides

These are the guides for the Facebook extension:

* [Setup Guide](guide_setup)
* [Login Guide](guide_login)

## Functions

These are the functions in the Facebook extension:

* [fb_login](home#fb_login)
* [fb_login_oauth](home#fb_login_oauth)
* [fb_logout](home#fb_logout)
* [fb_status](home#fb_status)
* [fb_graph_request](home#fb_graph_request)
* [fb_dialog](home#fb_dialog)
* [fb_check_permission](home#fb_check_permission)
* [fb_accesstoken](home#fb_accesstoken)
* [fb_request_read_permissions](home#fb_request_read_permissions)
* [fb_request_publish_permissions](home#fb_request_publish_permissions)
* [fb_user_id](home#fb_user_id)
* [fb_ready](home#fb_ready)
* [fb_init](home#fb_init)
* [fb_refresh_accesstoken](home#fb_refresh_accesstoken)
* [fb_send_event](home#fb_send_event)

## Constants

These are the constants used by the Facebook extension.

* [FacebookExtension2_PARAM](home#facebookextension2_param)
* [FacebookExtension2_EVENT](home#facebookextension2_event)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_login

This function starts a login, requesting the given list of permissions.

For every requested permission, a key is added to [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) with the value being either `"granted"` or `"declined"`.

See: [Facebook Login](https://developers.facebook.com/docs/facebook-login)

> [!NOTE]
>
>  This function is only supported on Android, iOS and HTML5.

> [!NOTE]
>
>  If your app asks for more than the default public profile fields and email, Facebook must review it before you release it. See [App Review(https://developers.facebook.com/docs/resp-plat-initiatives/individual-processes/app-review).]]

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_login(permissions)
> ```

|Argument|Type|Description|
|----|----|----|
|permissions|[DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm)|The permissions to request|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"facebook_login_result"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, as a string (one of `"success"`, `"cancelled"` or `"error"`)|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message, in case of an error|
|permission_status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A key-value pair added to [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) with the key the permission name and the value either `"granted"` or `"declined"`|

<br>

**Example:**

```gml
permissions = ds_list_create();
ds_list_add(permissions, "public_profile");
fb_login(real(permissions));
```
The code above logs in using [fb_login](home#fb_login), requesting the default `"public_profile"` permission.

If the login succeeds, a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) will be triggered:
```gml
if(async_load[?"type"] == "facebook_login_result")
{
    var _status = async_load[?"status"];
    if(_status == "success")
    {
        show_debug_message("Facebook Token: " + fb_accesstoken());

        show_debug_message("Permissions:");
        for(var i = 0;i < ds_list_size(permissions);i++)
        {
            var _permission = permissions[|i];
            show_debug_message($"{_permission}: {async_load[? _permission]}");
        };

        ds_list_destroy(permissions);
    }
    else if(_status == "cancelled")
    {

    }
    else if(_status == "error")
    {
        var _exception = ds_map_find_value(async_load, "exception");
        show_message_async(_exception);
    }
}
```
If the status equals `"success"`, the access token as well as the permissions are shown in a debug message.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_login_oauth

This function starts a login using OAuth.

The function sends a request to the Facebook API's OAuth endpoint.

OAuth authentication is supported on all platforms and can be used as an alternative login method on platforms that use the SDK (using [fb_login](home#fb_login)).

<br>

**Syntax:**

> ```gml
> fb_login_oauth(state)
> ```

|Argument|Type|Description|
|----|----|----|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique state value that's sent with the login request|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

See the OAuth section of the [Login Guide](guide_login) page for a detailed code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_logout

This function logs out of Facebook.

<br>

**Syntax:**

> ```gml
> fb_logout()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_status

This function returns the current login status.

This status can be one of the following values:

* `"IDLE"`
* `"PROCESSING"`
* `"FAILED"`
* `"AUTHORISED"`

<br>

**Syntax:**

> ```gml
> fb_status()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _status = fb_status();
show_debug_message(_status);
```
The above code requests the login status and outputs it in a debug message.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_graph_request

This function sends a request to the provided endpoint with the parameters defined as a set of key-value pairs.

See the [User reference](https://developers.facebook.com/docs/graph-api/reference/user#posts) for the possible key-value pairs.

See: [Graph API](https://developers.facebook.com/docs/graph-api/)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_graph_request(graph_path, http_method, params)
> ```

|Argument|Type|Description|
|----|----|----|
|graph_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the path to the endpoint in the graph to access|
|http_method|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the HTTP method to use. Can be one of the following: `"GET"`, `"POST"`, `"DELETE"`|
|params|[DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm)|The parameters to use, provided as key-value pairs|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"fb_graph_request"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the async request|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, as a string (one of `"success"`, `"cancelled"` or `"error"`)|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message, in case of an error|
|response_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The response text, if the request was successful|

<br>

**Example:**

```gml
fb_graph_request("me/friends", "GET", -1);
```
The code above gets the current user's friends.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_dialog

This function brings up a share dialog to share the given link on the user's Timeline.

See: [Sharing](https://developers.facebook.com/docs/sharing)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_dialog(link)
> ```

|Argument|Type|Description|
|----|----|----|
|link|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The link to share|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"fb_dialog"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, as a string (one of `"success"`, `"cancelled"` or `"error"`)|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message, in case of an error|
|postId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the post|

<br>

**Example:**

```gml
fb_dialog("www.gamemaker.io");
```
The code above brings up a share dialog to share the given URL.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_check_permission

This functions checks if the given permission is present in the current [access token](https://developers.facebook.com/docs/facebook-login/guides/access-tokens#usertokens).

<br>

**Syntax:**

> ```gml
> fb_check_permission(permission)
> ```

|Argument|Type|Description|
|----|----|----|
|permission|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the permission to check|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(!fb_check_permission("user_likes"))
{
    show_debug_message("Permission user_likes not granted.");
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_accesstoken

This function returns the current [access token](https://developers.facebook.com/docs/facebook-login/guides/access-tokens#usertokens).

If no access token exists an empty string `""` is returned.

<br>

**Syntax:**

> ```gml
> fb_accesstoken()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_request_read_permissions

This function reauthenticates the currently logged in user with read permissions.

> [!NOTE]
>
>  If your app asks for more than the default public profile fields and email, Facebook must review it before you release it. See [App Review(https://developers.facebook.com/docs/resp-plat-initiatives/individual-processes/app-review).]]

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_request_read_permissions(permissions)
> ```

|Argument|Type|Description|
|----|----|----|
|permissions|[DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm)|The permissions to request|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"facebook_login_result"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, as a string (one of `"success"`, `"cancelled"` or `"error"`)|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message, in case of an error|

<br>

**Example:**

```gml
var _permissions = ds_list_create();
ds_list_add(_permissions,
    "user_age_range",
    "user_birthday",
    "user_location"
);
fb_request_read_permissions(real(_permissions));
ds_list_destroy(_permissions);
```
The code above creates a [DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm) and adds a few permissions (scopes) to it. It then requests read permissions on this list of items. Finally, the list is destroyed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_request_publish_permissions

This function reauthenticates the currently logged in user with publish permissions.

> [!NOTE]
>
>  If your app asks for more than the default public profile fields and email, Facebook must review it before you release it. See [App Review](https://developers.facebook.com/docs/resp-plat-initiatives/individual-processes/app-review).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_request_publish_permissions(permissions)
> ```

|Argument|Type|Description|
|----|----|----|
|permissions|[DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm)|The permissions to request|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"facebook_login_result"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, as a string (one of `"success"`, `"cancelled"` or `"error"`)|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message, in case of an error|

<br>

**Example:**

```gml
var _permissions = ds_list_create();
ds_list_add(_permissions, "publish_actions");
fb_request_publish_permissions(real(_permissions));
ds_list_destroy(_permissions);
```
The code above creates a [DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm) and adds a permission (scope) to it. It then requests publish permissions on this list of items. Finally, the list is destroyed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_user_id

This function returns the user ID of the user that's currently logged in.

The user ID is a string of numbers that doesn't personally identify you but does connect to your Facebook profile and specific chats on Messenger.

If no valid user ID was found, an empty string `""` is returned.

<br>

**Syntax:**

> ```gml
> fb_user_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_ready

This function returns if the extension has been initialised. See [fb_init](home#fb_init).

<br>

**Syntax:**

> ```gml
> fb_ready()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!fb_ready()) { exit; }

// Call fb_* functions here
// ...
```
The code above checks if the Facebook extension has been initialised and exits the current block of code if not.
If code execution reaches the next line, calls to the `fb_*` functions can be made here.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_init

This function initialises the Facebook extension.

> [!NOTE]
>
>  This function must be called before using any other extension functions. Use [fb_ready](home#fb_ready) to check if the extension was initialised successfully.

<br>

**Syntax:**

> ```gml
> fb_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
fb_init();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_refresh_accesstoken

This function refreshes the current [access token](https://developers.facebook.com/docs/facebook-login/guides/access-tokens#usertokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> fb_refresh_accesstoken()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"fb_refresh_accesstoken"`|
|requestId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The status of the request, either `"success"` or `"error"`|
|exception|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The exception message in case of an error|

<br>

**Example:**

```gml
fb_refresh_accesstoken();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_send_event

This function logs a custom app event.

The function returns whether the event was sent successfully.

See: [App Events](https://developers.facebook.com/docs/app-events/overview/)

<br>

**Syntax:**

> ```gml
> fb_send_event(event_name, value_to_sum=undefined, event_params=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|event_name|[FacebookExtension2_EVENT](home#facebookextension2_event)|The name of the event to log|
|value_to_sum|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value to add to the sum for this event|
|event_params|[DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm)|The event parameters (one or more of [FacebookExtension2_PARAM](home#facebookextension2_param)) as key-value pairs|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _params = ds_list_create();
ds_list_add(_params,
    FacebookExtension2_PARAM_CONTENT_ID, "ContentIdTest",
    FacebookExtension2_PARAM_CURRENCY, "GBP",
    FacebookExtension2_PARAM_NUM_ITEMS, 3
);
fb_send_event(FacebookExtension2_EVENT_ADDED_TO_WISHLIST, 10, real(_params));
ds_list_destroy(_params);
```
The code above first creates a [DSList](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/DS_Lists.htm) and adds the key-value pairs to be used as the parameters to it. It then logs an "Added To Wishlist" event with these parameters, adding 10 to the value to sum for this event.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookExtension2_PARAM

> **Facebook Constants**: [EVENT_PARAM_*](https://developers.facebook.com/docs/reference/android/current/class/AppEventsConstants/)

This set of constants represents the possible event parameter types.

<br>

|Member|Description|
|----|----|
|`FacebookExtension2_PARAM_CONTENT_ID`|Parameter key used to specify an ID for the specific piece of content being logged about. This could be an EAN, article identifier, etc., depending on the nature of the app.|
|`FacebookExtension2_PARAM_CONTENT_TYPE`|Parameter key used to specify a generic content type/family for the logged event, e.g. "music", "photo", "video". Options to use will vary depending on the nature of the app.|
|`FacebookExtension2_PARAM_CURRENCY`|Parameter key used to specify currency used with logged event. E.g. "USD", "EUR", "GBP". See ISO-4217 for specific values.|
|`FacebookExtension2_PARAM_DESCRIPTION`|Parameter key used to specify a description appropriate to the event being logged. E.g., the name of the achievement unlocked in the `EVENT_NAME_ACHIEVEMENT_UNLOCKED` event.|
|`FacebookExtension2_PARAM_LEVEL`|Parameter key used to specify the level achieved in an `EVENT_NAME_LEVEL_ACHIEVED` event.|
|`FacebookExtension2_PARAM_MAX_RATING_VALUE`|Parameter key used to specify the maximum rating available for the `EVENT_NAME_RATE` event. E.g., "5" or "10".|
|`FacebookExtension2_PARAM_NUM_ITEMS`|Parameter key used to specify how many items are being processed for an `EVENT_NAME_INITIATED_CHECKOUT` or `EVENT_NAME_PURCHASE` event.|
|`FacebookExtension2_PARAM_PAYMENT_INFO_AVAILABLE`|Parameter key used to specify whether payment info is available for the `EVENT_NAME_INITIATED_CHECKOUT` event. `EVENT_PARAM_VALUE_YES` and `EVENT_PARAM_VALUE_NO` are good canonical values to use for this parameter.|
|`FacebookExtension2_PARAM_REGISTRATION_METHOD`|Parameter key used to specify the method the user has used to register for the app, e.g., "Facebook", "email", "Twitter", etc.|
|`FacebookExtension2_PARAM_SEARCH_STRING`|Parameter key used to specify the string provided by the user for a search operation.|
|`FacebookExtension2_PARAM_SUCCESS`|Parameter key used to specify whether the activity being logged about was successful or not. `EVENT_PARAM_VALUE_YES` and `EVENT_PARAM_VALUE_NO` are good canonical values to use for this parameter.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FacebookExtension2_EVENT

> **Facebook Constants**: [EVENT_NAME_*](https://developers.facebook.com/docs/reference/android/current/class/AppEventsConstants/)

This set of constants represents the possible built-in event names.

These constants are referenced by the following functions:

* [fb_send_event](home#fb_send_event)

<br>

|Member|Description|
|----|----|
|`FacebookExtension2_EVENT_ACHIEVED_LEVEL`|Log this event when the user has achieved a level in the app.|
|`FacebookExtension2_EVENT_ADDED_PAYMENT_INFO`|Log this event when the user has entered their payment info.|
|`FacebookExtension2_EVENT_ADDED_TO_CART`|Log this event when the user has added an item to their cart. The `valueToSum` passed to [fb_send_event](home#fb_send_event) should be the item's price.|
|`FacebookExtension2_EVENT_ADDED_TO_WISHLIST`|Log this event when the user has added an item to their wishlist. The `valueToSum` passed to [fb_send_event](home#fb_send_event) should be the item's price.|
|`FacebookExtension2_EVENT_COMPLETED_REGISTRATION`|Log this event when the user has completed registration with the app.|
|`FacebookExtension2_EVENT_COMPLETED_TUTORIAL`|Log this event when the user has completed a tutorial in the app.|
|`FacebookExtension2_EVENT_INITIATED_CHECKOUT`|Log this event when the user has entered the checkout process. The `valueToSum` passed to [fb_send_event](home#fb_send_event) should be the total price in the cart.|
|`FacebookExtension2_EVENT_RATED`|Log this event when the user has rated an item in the app. The `valueToSum` passed to [fb_send_event](home#fb_send_event) should be the numeric rating.|
|`FacebookExtension2_EVENT_SEARCHED`|Log this event when the user has performed a search within the app.|
|`FacebookExtension2_EVENT_SPENT_CREDITS`|Log this event when the user has spent app credits. The `valueToSum` passed to [fb_send_event](home#fb_send_event) should be the number of credits spent.|
|`FacebookExtension2_EVENT_UNLOCKED_ACHIEVEMENT`|Log this event when the user has unlocked an achievement in the app.|
|`FacebookExtension2_EVENT_VIEWED_CONTENT`|Log this event when the user has viewed a form of content in the app.|

<br>