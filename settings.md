<a id="top"></a>

# **Privacy Settings**

The switches that control what Meta's SDK collects and how Meta may use it. Everything here
is about consent and regional privacy law rather than about gameplay, and several of these are
worth setting **before** [fb_initialize](general#fb_initialize).

## Functions

Privacy and data-usage settings.

* [fb_set_auto_log_app_events_enabled](settings#fb_set_auto_log_app_events_enabled)
* [fb_auto_log_app_events_enabled](settings#fb_auto_log_app_events_enabled)
* [fb_set_advertiser_id_collection_enabled](settings#fb_set_advertiser_id_collection_enabled)
* [fb_advertiser_id_collection_enabled](settings#fb_advertiser_id_collection_enabled)
* [fb_set_event_data_usage_limited](settings#fb_set_event_data_usage_limited)
* [fb_event_data_usage_limited](settings#fb_event_data_usage_limited)
* [fb_set_data_processing_options](settings#fb_set_data_processing_options)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_set_auto_log_app_events_enabled

Turns Meta's automatic App Event logging on or off. When it is on - which is the SDK's
default - the SDK reports app installs, app launches and in-app purchases by itself, without you
calling anything.

Turn it off if your privacy policy or your consent flow requires the player to opt in first, then
turn it back on once they have. It has no effect on the events you send yourself with
[fb_send_event](app_events#fb_send_event) and friends.
> [!NOTE]
>
>  This can be called before [fb_initialize](general#fb_initialize), and should be if you need logging off
> from the very first launch - the SDK logs the activation event as soon as it starts up.

<br>

**Syntax:**

> ```gml
> fb_set_auto_log_app_events_enabled(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to let the SDK log automatically, `false` to stop it.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_auto_log_app_events_enabled

Returns whether Meta's automatic App Event logging is currently on. See
[fb_set_auto_log_app_events_enabled](settings#fb_set_auto_log_app_events_enabled).

<br>

**Syntax:**

> ```gml
> fb_auto_log_app_events_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the SDK is logging automatically, `false` otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_set_advertiser_id_collection_enabled

Controls whether the SDK collects the device's advertising identifier (the Google
Advertising ID on Android, the IDFA on iOS) and attaches it to the events it sends. With it off,
events are still reported but cannot be tied to an advertising profile, which costs you attribution
accuracy.

Turn it off until the player has consented to advertising tracking, and back on once they have.
> [!IMPORTANT]
>
>  On iOS this is not the whole story. Apple's App Tracking Transparency prompt governs
> whether the IDFA is available at all - enabling collection here does nothing if the player has not
> granted tracking permission through ATT.

<br>

**Syntax:**

> ```gml
> fb_set_advertiser_id_collection_enabled(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to allow collection, `false` to prevent it.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_advertiser_id_collection_enabled

Returns whether advertising identifier collection is currently allowed. See
[fb_set_advertiser_id_collection_enabled](settings#fb_set_advertiser_id_collection_enabled).

<br>

**Syntax:**

> ```gml
> fb_advertiser_id_collection_enabled()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if collection is allowed, `false` otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_set_event_data_usage_limited

Marks every App Event sent from this point on as limited-use, which tells Meta it may use the
data for measurement and analytics but not for ad targeting or audience building.

This is the coarse switch. For the finer-grained per-region control that
[Limited Data Use](https://developers.facebook.com/docs/marketing-apis/data-processing-options)
defines, use [fb_set_data_processing_options](settings#fb_set_data_processing_options) instead.

<br>

**Syntax:**

> ```gml
> fb_set_event_data_usage_limited(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to limit how Meta may use the event data, `false` for the default.|

<br>

**Returns:**

> [FacebookError](general#facebookerror)

[FacebookError](general#facebookerror).Ok on success, or
[FacebookError](general#facebookerror).NotInitialized on Android if [fb_initialize](general#fb_initialize) has not completed
yet. On iOS the setting applies whatever the SDK's state, so Ok is always returned.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_event_data_usage_limited

Returns whether App Event data is currently marked as limited-use. See
[fb_set_event_data_usage_limited](settings#fb_set_event_data_usage_limited).

<br>

**Syntax:**

> ```gml
> fb_event_data_usage_limited()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if event data usage is limited, `false` otherwise. Returns `false` on
Android when the SDK is not initialized yet.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# fb_set_data_processing_options

Sets Meta's
[Data Processing Options](https://developers.facebook.com/docs/marketing-apis/data-processing-options),
the mechanism used to comply with the CCPA and similar regional privacy laws. Passing `["LDU"]`
puts the player into Limited Data Use, where Meta processes their data as a service provider
instead of using it for its own advertising purposes.

`country` and `state` are Meta's own numeric geography codes. Pass `0` for both to have Meta infer
the location from the request's IP address, which is the usual choice. Passing an **empty** options
array turns Limited Data Use back off.
> [!NOTE]
>
>  Call this before [fb_initialize](general#fb_initialize) if the player is already known to require
> Limited Data Use, so it applies to the SDK's own automatic events too.

<br>

**Syntax:**

> ```gml
> fb_set_data_processing_options(options, country, state)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data processing options, e.g. `["LDU"]`. An empty array clears<br>them.|
|country|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Meta's country code, or `0` to let Meta infer it. `1` is the United States.|
|state|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Meta's state code, or `0` to let Meta infer it. `1000` is California.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
// Enable Limited Data Use, letting Meta infer the geography.
fb_set_data_processing_options(["LDU"], 0, 0);

// Enable it explicitly for California, USA.
fb_set_data_processing_options(["LDU"], 1, 1000);

// Turn it back off.
fb_set_data_processing_options([], 0, 0);
```

<br>


---
