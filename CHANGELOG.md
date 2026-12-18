## **v0.16.0 - 21/11/2026 - Beta Build**

[![Downloads](https://img.shields.io/github/downloads/nltp-ashes/Nanosuit/v0.16.0/total?label=Downloads)]()

**• Additions :**

**• Changes :**
> - Improved the tactical map's performance (about 2.5x cheaper to update);
> - Improved the HUD's performance (no longer updated twice per frame);
> - The HUD's status indicators now refresh once per second, like vanilla;
> - The tactical map no longer routes task targets on other levels through level changers the player hasn't unlocked yet;
> - The tactical map now takes the distance between levels into account when picking the route to a task target on another level;
> - A stalker or mutant that is also a task target now shows both markers on the tactical map, with the task marker always on top;

**• Bug fixes :**
> - Fixed tactical map pointing task targets on other levels to the first level changer listed in the configs, instead of the one starting the shortest route;
> - Fixed tactical map not showing the marker of offline task targets;
> - Fixed tactical map not showing the marker of the anomaly scan task;
> - Fixed tactical map not showing the marker of the guide task when its destination is on another level;
> - Fixed tactical map hiding the marker of task targets of some object types;

**Note :** For addon authors, the tactical map can be extended by wrapping `nanosuit_ui_tacmap.ui_tacmap:create_sources` and adding layers to `nanosuit_utils.tacmap_layers_enum` (see the `nanosuit_ui_tacmap.script` header).
