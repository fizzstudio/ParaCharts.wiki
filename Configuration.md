# Configuration

## Descriptor files

ParaCharts's settings are organized into a hierarchical tree structure. 

Settings are described by JSON files stored under the `lib/config` directory. JSON files in this directory have the following keys:
- `family`: type = string; the family to which the settings in the file belong (currently unused)
- `ref`: type = string; dotted path to another setting group from which this group inherits (optional)
- `settings`: type = object; provides a mapping of setting keys to objects of type `SETTING_DESCRIPTOR` (see below)

### `SETTING_DESCRIPTOR`
Objects of this type describe an individual setting, and may have the following keys:
- `label`: type = string; dotted path to a localized label string
- `description`: type = string; human-readable description of the setting
- `type`: type = string; type of the setting; may be a basic TypeScript type, such as `number`, `string`, or `boolean`, or one of a number of special predefined type names (see below)
- `default`: type = string, number, or boolean; default value of the setting
- `control`: type = string; type of the control to be used to represent the setting in the ParaCharts control panel; allowed values are `checkbox`, `textfield`, `dropdown`, `slider`
- `controlOptions`: type = object; control-specific key-value pairs used to configure the control
- `panel`: type = string; control panel tab in which the setting will be placed (optional; currently unused)
- `parentView`: type = string; string (generally a dotted path) determining where in the control panel a setting will appear

### Setting subgroups
Settings may appear in a file with the name `SETTING_GROUP.json`, or in a directory named `SETTING_GROUP` in a file named `index.json`. The latter approach is used to introduce setting subgroups. Subgroup files are placed in the same folder as `index.json`, named `SUBGROUP.json`. Subgroup file content takes the same format as normal setting descriptor files.

### Setting inheritance
Setting descriptor files may include the `ref` key to inherit content from other setting groups. For example, a group may provide only default values for its settings, and inherit all other descriptor properties from another group.

## Implementation and API
Settings are also stored internally as a hierarchical tree mapping settings to their values. The setting tree is stored as the `config` property of the `ParaState` object.

The `config` property is itself reactive: assigning to it causes the `ParaView` to update. We want mutation of the setting tree (i.e., changing a setting) to trigger such updates. The [Immer](https://immerjs.github.io/immer/) library is used to handle efficient editing of the tree for this purpose. The tree itself is treated as immutable, and a new tree object is created and reassigned whenever a setting is changed.

The API method used for changing setting values is `ParaState.updateConfig()`. The first argument to this method is an updater function that receives as *its* first parameter a draft setting tree object to which changes are made. Any number of settings may be changed at once by modifying the draft object.

### Observing setting changes
For every setting that gets modified by a call to `updateConfig()`, `ParaChart.settingDidChange()` is called with the dotted path of the changed setting, along with the old and new setting values. This method in turn calls `settingDidChange()` on the `ParaView` and the caption box. The `ParaView` in turn calls `settingDidChange()` on the document view, which causes the same method to be called on all views in the view tree. In this way, setting changes can be easily observed and reacted to by views and other entities.