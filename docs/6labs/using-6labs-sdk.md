# Using 6Labs SDK

This section shows you how to integrate the 6Labs SDK into your iOS and Android apps on Unity.

## 1. Download and Import the Module

The 6Labs SDK is included as a Unity package file `SixLabsSDK-1.0.0.unitypackage`.

Add the module to your Unity project:

1. Download the package containing the latest version of 6Labs SDK for Unity.
2. Import the package into your Unity project:
   - Click on **Assets > Import Package > Custom Package**.
   - Select `SixLabsSDK-1.0.0.unitypackage` from your system.
   - Click on **Import**.

## 2. Start Gameplay Capture

Use the `Init()` method to initialize the SDK and start the gameplay capture process:

```csharp
SixLabsSDK.Instance.Init(
    inGameId: "<optional_player_in_game_id>",
    developerPayload: "<optional_developer_payload_here>"
);
```

### Important information

- Ensure that you obtain user consent before initiating gameplay capture. The SDK does not automatically request permission; consent handling must be implemented in your game logic.
- As a suggested best practice, include a disclosure of gameplay recording in your game’s EULA or privacy policy.

### Reference

Method signature:

```csharp
public void Init(string inGameId = null, string developerPayload = null)
```

Parameters:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `inGameId` | `string` | No | Optional user identifier within the game. If not passed, it defaults to an empty string. |
| `developerPayload` | `string` | No | Optional developer-defined metadata associated with the session. This value is forwarded as-is with the capture request and can be used to attach custom tracking or contextual information. |

`developerPayload` examples:

- Acquisition channel
- Campaign ID
- User segment (new, returning, whale)
- Internal reference identifiers

## 3. Advanced Capture Controls

In most integrations, calling `Init()` is sufficient to begin the capture flow. For advanced or custom capture control, use `StartCapture()` and `StopCapture()` directly.

### 3.1 Start Capture

Use `StartCapture()` when you want to explicitly control when gameplay capture begins.

```csharp
SixLabsSDK.Instance.StartCapture(
    inGameId: "<optional_player_in_game_id>",
    developerPayload: "<optional_developer_payload_here>"
);
```

Method signature:

```csharp
public void StartCapture(string inGameId = null, string developerPayload = null)
```

Parameters:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `inGameId` | `string` | No | Optional user identifier within the game. If not passed, it defaults to an empty string. |
| `developerPayload` | `string` | No | Optional developer-defined metadata associated with the session. This value is forwarded as-is with the capture request and can be used to attach custom tracking or contextual information. |

### 3.2 Stop Capture

Use `StopCapture()` to stop the active gameplay capture session.

```csharp
SixLabsSDK.Instance.StopCapture();
```

Important information:

- Stops the active gameplay capture session.
- You can call `StartCapture()` again later to begin a new session.

Document Rev. 1.0
