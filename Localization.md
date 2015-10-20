## Definition
Localization is saved in a ".leyegui" file with UTF-8 encoding. Keys are used to map elements to entries.

```
SettingsHeader     =Einstellungen
SettingsBackButton =Zurück
```

## Usage
The path to the localization file is an optional parameter of the initial GUI creation function of the interface.
```C++
eyegui::GUI* eyegui::createGUI(
    int width,
    int height,
    std::string fontFilepath = "",
    eyegui::CharacterSet characterSet = eyegui::CharacterSet::US_ENGLISH,
    std::string localizationFilepath = "");
```
To use an entry as text content of an element, one has to use the same key in the localization file as in the elements "key" attribute. For example, the [[TextBlock|Elements#textblock]] displays text which can be defined in a localization file. One can create for each supported language one localization file with the same keys and different entries.