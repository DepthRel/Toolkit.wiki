###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit)


[AppSettings](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit/AppSettings.cs) - singleton for storing application settings. The main purpose is to store settings and receive data by key.

The main features of the class:
```csharp
string name = "Dev";
AppSettings.Setting["name"] = name;

// AppSettings.Setting["name"] will return "Dev"
if (name == (string)AppSettings.Setting["name"])
{
    // Will be true
}

// Contain "Dev" setting by "name" key
var actualSettings = AppSettings.Setting.AvailableSettings();

// "Dev" by key "name" was removed
AppSettings.Setting.RemoveSetting(name);

// Thrown KeyNotFoundException because "name" was removed early
if (name == (string)AppSettings.Setting["name"]) {}

// But this will return null
string setting = AppSettings.Setting.TryGetSetting("name");
```