
# Descriptor files

ParaCharts's settings are organized into a hierarchical tree structure. 

Settings are described by JSON files stored under the `lib/config` directory. JSON files in this directory have the following keys:
- `family`: type = string; the family to which the settings in the file belong (currently unused)
- `ref`: type = string; dotted path to another setting group from which this group inherits (optional)
- `settings`: type = object; provides a mapping of setting keys to objects of type `SETTING_DESCRIPTOR` (see below)

## `SETTING_DESCRIPTOR`
Objects of this type describe an individual setting, and may have the following keys:
- `label`: type = string; dotted path to a localized label string to be displayed in the UI (optional)
- `description`: type = string; human-readable description of the setting
- `type`: type = string; type of the setting; may be a basic TypeScript type, such as `number`, `string`, or `boolean`, or one of a number of special predefined type names (see below)
- `default`: type = string, number, or boolean; default value of the setting
- `control`: type = string; type of the control to be used to represent the setting in the ParaCharts control panel; allowed values are `checkbox`, `textfield`, `dropdown`, `slider` (optional)
- `controlOptions`: type = object; control-specific key-value pairs used to configure the control (optional)
- `advanced`: type = boolean; whether the setting is considered advanced (optional; currently unused)
- `panel`: type = string; control panel tab in which the setting will be placed (optional; currently unused)
- `parentView`: type = string; string (generally a dotted path) determining where in the control panel a setting will appear (optional)
- `keywords`: type = array of string; list of keywords tagging the setting (optional; currently unused)

## Setting subgroups
Settings may appear in a file with the name `SETTING_GROUP.json`, or in a directory named `SETTING_GROUP` in a file named `index.json`. The latter approach is used to introduce setting subgroups. Subgroup files are placed in the same folder as `index.json`, named `SUBGROUP.json`. Subgroup file content takes the same format as normal setting descriptor files.

## Setting inheritance
Setting descriptor files may include the `ref` key to inherit content from other setting groups. For example, a group may provide only default values for its settings, and inherit all other descriptor properties from another group.

## Descriptor files to TypeScript
The descriptor files themselves serve as input to a python script (`lib/config/build_settings.py`) that generates three TypeScript files:
- `lib/config/config_defaults.ts`: contains the default values for each setting in the tree
- `lib/config/config_metadata.ts`: loads the descriptor files and allows them to be accessed at runtime
- `lib/config/config_types.ts`: provides TypeScript types for each setting 
When modifications are made to descriptor files, rerun the script to regenerate these files.

# Implementation and API
Settings are also stored internally as a hierarchical tree mapping settings to their values. The setting tree is stored as the `config` property of the `ParaState` object.

The `config` property is itself reactive: assigning to it causes the `ParaView` to update. We want mutation of the setting tree (i.e., changing a setting) to trigger such updates. The [Immer](https://immerjs.github.io/immer/) library is used to handle efficient editing of the tree for this purpose. The tree itself is treated as immutable, and a new tree object is created and reassigned whenever a setting is changed.

The API method used for changing setting values is `ParaState.updateConfig()`. The first argument to this method is an updater function that receives as *its* first parameter a draft setting tree object to which changes are made. Any number of settings may be changed at once by modifying the draft object.

## Accessing and changing the setting tree
Retrieving the value of a setting from the tree is typically done using standard JavaScript notation; e.g., `config.ui.isVoicingEnabled`. To change a setting, assign to a property of the draft object within the updater function passed to `updateConfig()`:
```javascript
paraState.updateConfig(draft => {
    draft.ui.isVoicingEnabled = true;
});
```
There may be situations when you want to access or modify a setting given a dotted path string rather than using JavaScript property notation. In such cases, the `SettingsManager` (`lib/state/settings_manager.ts`) class is useful, in particular its static `get()` and `set()` methods, which take a dotted setting path and setting tree and access or modify the setting, respectively.

## Observing setting changes
For every setting that gets modified by a call to `updateConfig()`, `ParaChart.settingDidChange()` is called with the dotted path of the changed setting, along with the old and new setting values. This method in turn calls `settingDidChange()` on the `ParaView` and the caption box. The `ParaView` in turn calls `settingDidChange()` on the document view, which causes the same method to be called on all views in the view tree. In this way, setting changes can be easily observed and reacted to by views and other entities.

## External API
ParaCharts provides a number of external API methods for accessing and manipulating the settings tree:
- `getConfigSetting(settingPath: string): ConfigSetting`: Get a setting value from a dotted path.
- `getConfigSettings(settingPaths: string[]): SettingsInput`: Get multiple setting values.
- `getAllConfigSettings(): SettingsInput`: Get the values of all settings.
- `setConfigSetting(settingPath: string, value: ConfigSetting)`: Set a setting value.
- `setConfigSettings(settingsInput: SettingsInput)`: Set multiple setting values.
- `getConfigGroupMetadata(path: string): ConfigGroupMetadata | undefined`: Get config group metadata, i.e., descriptor file contents.
- `getConfigSettingsMetadata(keywords: string[]): ConfigGroupSettingsMetadata`: Get config settings metadata matching all given keywords.
