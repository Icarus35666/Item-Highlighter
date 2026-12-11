
## Item Highlighter

Version 2.0

---

## Features

Item Highlighter helps users quickly locate and highlight features across multiple layers using attribute values.
Instead of manually searching through attribute tables and navigating between layers, users can select predefined values from simple dropdown lists.
Matching features are automatically highlighted and the map view zooms to their location. Custom highlight colors and styles can be configured for each layer.
Itemhighlighter give also the possibility to export highlight items to QGIS memory layers that allows PDF exportation or use the Qgis layout.

## Installation

1. Download or clone the repository.
2. Copy the plugin folder into the QGIS plugins directory.
For QGIS3 :(C:\Users\"..."\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\item_highlighter)
For QGIS4 :(C:\Users\"..."\AppData\Roaming\QGIS\QGIS4\profiles\default\python\plugins\item_highlighter)
3. Restart QGIS.
4. Enable the plugin from:

```text
Plugins > Manage and Install Plugins
```

---

## Usage

1. Add layer. 
2. Configure your Hightlight.
3. Save and Load the settings.
4. Select values from the generated comboboxes.
5. View highlighted features directly on the map canvas.


###	Multi-Configuration Highlighting
Support for multiple simultaneous highlight configurations.
Multiple configurations can be created from the same layer using different fields and styles.
Independent management of each configuration.
	
### Highlight Preview
Added live style preview for each configuration.
Preview automatically reflects colors, border width and halo settings.
Geometry-aware rendering for points, lines and polygons.
	
###	Keep Highlights

Added Keep option per configuration.
Allows highlights from different layers and configurations to remain visible simultaneously.
	
###	Halo Support

Configurable halo color and width.
Halo rendering for points, lines and polygons.
Support for transparent halo colors.
	
###	Layer Actions

Added per-configuration actions:
⚙ Edit configuration
🧹 Clear configuration highlights
🗑 Delete configuration

###	Global Actions
Clear All Highlights.
 Reset All Configurations.
	
###	JSON Persistence

Save configurations to JSON files.
Example:

```json
    {
        "layer": "Batiments_Reseaux",
        "field": "id",
        "borderColor": "#ff00ffff",
        "fillColor": "#5500ff00",
        "borderWidth": 2.0,
        "haloEnabled": false,
        "haloColor": "#ffffffff",
        "haloWidth": 6.0
    },
```

Load configurations from JSON files.

Preservation of all styling and highlighting settings.
	
###	Export Highlights

Export highlighted features to QGIS memory layers.
One exported layer per configuration.
Exported layers preserve:
- geometry
- border color
- fill color
- border width
Compatible with:
- QGIS Layouts (Except for the halo, use Qgis rendering effects in temporary Layers generated)
- PDF export
- Image export
	
###	User Interface Improvements

Dynamic creation of configuration widgets.
Improved scrolling and widget management.
Tooltips added to action buttons.
Automatic adaptation of settings according to geometry type.
Fill settings hidden for line layers.
Validation of mandatory fields before creating a configuration.
	
###	Highlight Management

Per-configuration highlight tracking.
Per-configuration clear operation.
Automatic cleanup of highlights and halos when:
- deleting a configuration
- clearing highlights
- resetting the plugin
- closing the plugin
	
###	Supported Geometry Types

Points
Lines
Polygons

---


## Requirements

- QGIS 3.X
- QGIS 4.X
- Python 3
- PyQt5

---

## Changelog
Version 2.0
- Complete multi-configuration redesign
- Highlight preview widget
- Keep highlights option
- Halo support
- Transparent colors support
- Edit configuration action
- Delete configuration action
- Clear configuration action
- Clear All action
- JSON save/load improvements
- Export highlights to memory layers
- Improved UI and stability

Version 1.0.3
- Fix the issue where the setting doesn't apply when setting up a new configuration without restarting the plugin.

Version 1.0.2
- Try to fix Qt6 check issue on Qgis plugin repository

Version 1.0.1
- Added QGIS 4 / Qt6 compatibility
- Updated metadata
- Updated changelog
- Fixed Qt5/Qt6 compatibility issues   

Version 1.0 Stable
- Added JSON save/load support
- Added reset button
- Added layer not found warning
- Added no feature found warning
- Improved dialog management
- Improved canvas interaction
- Prevented multiple plugin instances
- Improved configuration handling

---

## Author

François Thouanel
INSA Rennes

---

## License
This project is released under the GNU General Public License (GPL v2 or later).

