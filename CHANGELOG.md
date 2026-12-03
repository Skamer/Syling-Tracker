# 2.14.7

##### Forever

- Removed options that are not relevant to Forever.
- Added support for profession recipes.

---

## 2.14.6

###### FIXES

- Fixed a typo in SavedVariables. ([ticket #242](https://github.com/Skamer/Syling-Tracker/issues/242))
- Fixed an issue where the filter bar wasn't hidden when collapsing the quest content.

##### Forever

- The filter bar option is now available in Forever.

---

## 2.14.5

##### Forever

###### FIXES

- Fixed an error preventing the color picker from opening. ([ticket #241](https://github.com/Skamer/Syling-Tracker/issues/241))
- Fixed an error triggered when a quest has a quest item.

---

## 2.14.4

###### FIXES

- Fixed an issue where the quest timer wouldn't start.

##### Forever

- Fixed a performance issue when interacting with the tracker scrollbar.

---

## 2.14.3

##### Forever

- Initial support

---

## 2.14.2

##### Forever

- Allowed the addon to load in Forever.

---

## 2.14.1

###### NEW

- Added an option to hide the filter bar for quests.

---

## 2.14.0

> **IMPORTANT !**
> This version requires Scorpio version r262 or higher.

###### NEW

- Added a filter bar for quests and campaign quests. There are 4 filters : quests on current zone, completed quests, dungeon quests and raid quests. ([ticket #235](https://github.com/Skamer/Syling-Tracker/issues/235))

###### CHANGES

- Removed the content "Quest - Current Map", replaced by the filter bar.

###### FIXES

- Fixed an issue where the tracker scrollbar thumb position was not updating when the scroll content size changed.

---

## 2.13.8

###### NEW

- Added a content for showing only the quests on the current zone. ([ticket #235](https://github.com/Skamer/Syling-Tracker/issues/235))

---

## 2.13.7

- Updated the toc version for the 12.1.0

###### FIXES

- Fixed an error that prevented the scrollbar from working.

---

## 2.13.6

- Updated the toc version.

---

## 2.13.5

###### NEW

- Added an option for hiding the achievement icon.

---

## 2.13.4

###### FIXES

- Fixed an issue where a ticker was created when it wasn't needed. ([ticket #227](https://github.com/Skamer/Syling-Tracker/issues/227))

---

## 2.13.3

**IMPORTANT !**

The click action for quests has been changed. Now, clicking a quest will open the map in the quest's zone without selecting the quest directly. I had to update this behavior because the previous one could annoying issues: it could indirectly taint the world map, trigger protected errors and in certain case break the Blizzard tooltip.

For users who want the previous behavior, you can revert this change in the "General" options by checking "Use Secure Quest Features". If you encounter any issues and you find them annoying, i recommend to uncheck it and doing /reload.

Once i find a solution that allow the old behavior without causing issues, i'll do an update to restore it.

---

## 2.13.2

###### FIXES

- Improved the handling of widgets for Scenario.

---

## 2.13.1

###### NEW

- Added textures for Midnight dungeons.
- Added deDE locale. (thanks to @DlargeX)

---

## 2.13.0

###### NEW

- Added support for Endeavors. ([ticket #199](https://github.com/Skamer/Syling-Tracker/issues/199))

###### FIXES

- Updated the Wowhead links for ruRU locale. ([ticket #209](https://github.com/Skamer/Syling-Tracker/issues/209))

---

## 2.12.2

###### NEW

- Added Narcissus addon support for Achievements. Clicking on an achievement will open the Narcissus Achievement Panel if the "Use As Primary Achievement Panel" option is enabled in the Narcissus settings. ([ticket #201](https://github.com/Skamer/Syling-Tracker/issues/201))

---

## 2.12.1

###### FIXES

- Fixed an issue where a world quest could be removed while the player was still in its area.

---

## 2.12.0

###### NEW

- Added "Content Order" tab to tracker settings with drag-and-drop controls for configuring display order of different content types. ([ticket #189](https://github.com/Skamer/Syling-Tracker/issues/189), [pull request #200](https://github.com/Skamer/Syling-Tracker/pull/200), thanks to @PanoramicPanda)

---

## 2.11.4

- Removed temporarily or permanently the Mythic + pull percentage feature (depending on whether it can be restored with the new API).

###### FIXES

- Fixed an error that occurred after loading.

---

## 2.11.3

###### FIXES

- Fixed the "Retrieving item data" error for collectibles. ([ticket #196](https://github.com/Skamer/Syling-Tracker/issues/196))

---

## 2.11.2

###### FIXES

- Fixed an issue where left-clicking a collectible would not open the map to the tracked location. ([ticket #196](https://github.com/Skamer/Syling-Tracker/issues/196))

---

## 2.11.1

###### NEW

- Added a **Test Mode** for Auto Quests to make changes easier to preview.
- Added new Auto Quest options: **Quest Name** and **Sub Text**.

###### FIXES

- Fixed multiple issues where Auto Quests related options were not working correctly. ([ticket #194](https://github.com/Skamer/Syling-Tracker/issues/194))

---

###### FIXES

## 2.11.0

- Added initial support for Midnight.

---

## 2.10.11

- Updated the toc version for 11.2.7

---

## 2.10.10

##### Classic

###### FIXES

- Fixed an issue where the quests wasn't displayed when changing their watching status. ([ticket #188](https://github.com/Skamer/Syling-Tracker/issues/188))

---

## 2.10.9

##### Classic

###### FIXES

- Fixed a critical error preventing the addon to work. ([ticket #188](https://github.com/Skamer/Syling-Tracker/issues/188))

---

## 2.10.8

###### NEW

- Added a way to change the poi button to RIGHT

###### FIXES

- Fixed an issue where the text value in an editbox isn't correctly cleared when reused in the options.
- Fixed an issue where the tracker name wasn't displayed after creation in the options.

---

## 2.10.7

###### NEW

- The quest categories can now be minimized. ([ticket #9](https://github.com/Skamer/Syling-Tracker/issues/9)), ([ticket #96](https://github.com/Skamer/Syling-Tracker/issues/96))

---

## 2.10.6

###### NEW

- Added options to change the Format Type and Current Pull Format Type for Enemy Forces in Mythic +

---

## 2.10.5

###### NEW

- Added initial options for Mythic +.

---

## 2.10.4

###### NEW

- Added an option to customize the text format of the **"new"** indicator.

---

## 2.10.3

###### FIXES

- Quest names now resize dynamically based on their font and text length. ([ticket #181](https://github.com/Skamer/Syling-Tracker/issues/181))

---

## 2.10.2

###### FIXES

- Resolved a problem where the height of objective text didn't update properly based on its content. ([ticket #181](https://github.com/Skamer/Syling-Tracker/issues/181))

---

## 2.10.1

##### MoP Classic

###### NEW

- Added the support of **"new"** indicator for quests.

---

## 2.10.0

###### NEW

- Quests can now show a **"new"** indicator.
- Added settings to choose when a quest stops being marked as new.

**Note:** This feature is currently only available on Retail. Support for Classic and MoP Classic will be added in a future update.

---

## 2.9.14

##### MoP Classic

###### FIXES

- Fixed an error when enabling the advanced visibility rules for trackers.

---

## 2.9.13

###### FIXES

- Fixed an error when loading in a world quest zone. ([ticket #178](https://github.com/Skamer/Syling-Tracker/issues/178))

---

## 2.9.12

- Added koKR locales.

---

## 2.9.11

###### FIXES

- Fixed an error relative to quest reward tooltip. ([ticket #172](https://github.com/Skamer/Syling-Tracker/issues/172))

---

## 2.9.10

###### FIXES

- Fixed an error triggered when a quest reward had no icon. It now falls back to question mark icon. ([ticket #172](https://github.com/Skamer/Syling-Tracker/issues/172))

---

## 2.9.9

- Updated the toc version for 11.2.0

---

## 2.9.8

##### MoP Classic

- Added initial support for scenario.

---

## 2.9.7

##### MoP Classic

- Fixed an lua error triggered at login. ([ticket #168](https://github.com/Skamer/Syling-Tracker/issues/168))

---

## 2.9.6

- Updated the method for hiding the Blizzard Objective Tracker.

---

## 2.9.5

##### Classic

###### FIXES

- Updated Wowhead links for Vanilla and Mists of Pandaria.

---

## 2.9.4

##### MoP Classic

###### FIXES

- Fixed errors caused by some quests having certain tags.

---

## 2.9.3

##### MoP Classic

###### FIXES

- Fixed an issue where quests were not displayed when the game had no cache and it was the player's first login.

---

## 2.9.2

###### FIXES

- Fixed an issue where the World Quests and Bonus Tasks modules weren't enabled automatically when it should be. ([ticket #165](https://github.com/Skamer/Syling-Tracker/issues/165))

---

## 2.9.1

- Updated the toc version for 11.1.7.
- Updated ruRU locales.

---

## [2.9.0](https://github.com/Skamer/Syling-Tracker/discussions/148#discussioncomment-13431932)

- Changed how tracker IDs work ([more details here](https://github.com/Skamer/Syling-Tracker/discussions/148#discussioncomment-13431932)).
- All slash commands are now case insensitive.
- The **"Content Tracked"** section in the tracker options is now displayed in two columns.

###### NEW

- Added a new **"Macros"** tab in the tracker options to display the list of macros.

---

## 2.8.10

###### FIXES

- Fixed an issue where the objectives for the Shipping & Handling scenario were not displayed. ([ticket #157](https://github.com/Skamer/Syling-Tracker/issues/157))
- Updated the click behavior of Activities, Profession Recipes and Achievements. ([ticket #158](https://github.com/Skamer/Syling-Tracker/issues/158))

---

## 2.8.9

- Added initial support for Mist of Pandaria Classic.

---

## 2.8.8

###### FIXES

- Fixed an issue where the pet border color incorrectly used the background color setting instead of border color setting.

---

## 2.8.7

###### NEW

- Clicking on a pet will now open the pet journal.

###### FIXES

- Fixed an issue where the quest height wasn't enough when an item is visible.

---

## [2.8.6](https://github.com/Skamer/Syling-Tracker/discussions/148#discussioncomment-13100201)

###### NEW

- Added new slash commands: `/slt toggle` and `/slt tenable` ([more details here](https://github.com/Skamer/Syling-Tracker/discussions/148#discussioncomment-13100201)). ([ticket #139](https://github.com/Skamer/Syling-Tracker/issues/139))

---

## 2.8.5

###### FIXES

- Fixed an issue with the checkbox in the options.
- Fixed issues relative to pets in the options.

###### NEW

- Added new options for changing the font and the text color for the pet name in the options.
- Added new options for changing the background and border color for the pet in the options.

---

## 2.8.4

- Removed "CENTER" point for relative point in the tracker position. NOTE: If you choiced this value before this update, you may need to reset the position of your tracker.

###### FIXES

- Fixed an issue where the tracker position was incorrect after a reload if your tracker "Scale" setting is different of "1". ([ticket #122](https://github.com/Skamer/Syling-Tracker/issues/122))
- Fixed a case where changing the tracker position with sliders in the options will rollback the tracker to previous position.

---

## 2.8.3

- Updated the visual of panel for options.

---

## [2.8.2](https://github.com/Skamer/Syling-Tracker/discussions/148#discussioncomment-12900927)

###### NEW

- Added the support for Horrific Visions.
- New options relative to Horrific Visions have been added in Scenario options.

---

## 2.8.1

###### NEW

- The pets can now be displayed by column. The number of column can be changed from the options.

---

## 2.8.0

###### NEW

- Added the support for PetTracker. ([ticket #136](https://github.com/Skamer/Syling-Tracker/issues/136))

---

## 2.7.3

###### NEW

- Added visibility policy setting for quest level in the options.

---

## 2.7.2

###### FIXES

- Fixed an issue where the ContentManager could incorrectly adds a content to a tracker when this one is re-enabled.

---

## 2.7.1

###### NEW

- Added a way for changing the text color for the achievement name in the options. ([ticket #135](https://github.com/Skamer/Syling-Tracker/issues/135))
- Added options for changing the achievement description. ([ticket #135](https://github.com/Skamer/Syling-Tracker/issues/135))

##### Classic

###### FIXES

- Fixed the ColorPicker.

---

## 2.7.0

###### NEW

- Added a way to hide the completed objectives for an achievement in the options. (ref [ticket #134](https://github.com/Skamer/Syling-Tracker/issues/134))

---

## 2.6.15

##### Classic

- Removed the option categories which are not relevant to Vanilla and Cataclysm.

---

## 2.6.14

###### FIXES

- Did some improvements for the dropdown in the options.

---

## 2.6.13

###### NEW

- Shift + Left Clicking on a quest will now unwatch it.

---

## 2.6.12

###### FIXES

- Fixed an issue where the tracker cannot be resized from the resizer after a loading.
- Fixed an issue where the visibility rules having 'false' as value rollback to default value.

---

## 2.6.11

###### FIXES

- Fixed an error occurred sometimes when resetting the data.
- Fixed a case where the affix frame is still displayed even when there is no affix to display.
- Updated the time lost on deaths in mythic + (this is for taking as account the changes done for the season 2 and the recent hotfix).

---

## 2.6.10

###### NEW

- Added a feature for displaying the rewards in the quest tooltip. If you want this one, you need to enable from the options as it's disabled by default.

---

## 2.6.9

- Bumped the toc version for 11.1.0

---

## 2.6.8

###### FIXES

- Fixed [ticket #131](https://github.com/Skamer/Syling-Tracker/issues/131): the data related to activities were missing on the first loading.

---

## 2.6.7

###### NEW

- Added [ticket #120](https://github.com/Skamer/Syling-Tracker/issues/120): a way for showing the tooltip when mouseover a quest.
- Added ruRU locales.

---

## 2.6.6

###### FIXES

- Fixed [ticket #128](https://github.com/Skamer/Syling-Tracker/issues/128): the activities were not added after being tracked.

---

## 2.6.5

- Added a temporary command for [ticket #121](https://github.com/Skamer/Syling-Tracker/issues/121): `/slt showMapForQuestDetails value` (value can be true, false or nil).

---

## 2.6.4

##### Cataclysm

###### FIXES

- Fixed [ticket #126](https://github.com/Skamer/Syling-Tracker/issues/126) : an AutoQuest error.

---

## 2.6.3

###### NEW

- Added [ticket #88](https://github.com/Skamer/Syling-Tracker/issues/88) : options for the auto quests popup.

---

## 2.6.2

###### NEW

- Added [ticket #117](https://github.com/Skamer/Syling-Tracker/issues/117) : a way for changing the horizontal alignment for quest names in the options.

###### FIXES

- Fixed an issue where sometimes the tab content could become blank in the options.
- Fixed an issue where the font of an element would be unexpectedly be changed when navigating in its options.

---

## 2.6.1

- Added zhCN locales.

---

## 2.6.0

- Added the localization support.

---

## 2.5.8

- Bumped the toc version for 11.0.5

##### Vanilla

###### FIXES

- Fixed the quests loading.

---

## 2.5.7

###### NEW

- In Mythic +, the key will now be automatically sloted.

###### FIXES

- Updated the Mythic + timer for matching the behavior of Blizzard timer: the death players will no longer advance the timer when the key is depleted.

---

## 2.5.6

###### FIXES

- Fixed an issue where the timer wasn't correctly advanced on death players for Mythic + (level 7 and above).

---

## 2.5.5

##### Vanilla

###### FIXES

- Fixed [ticket #112](https://github.com/Skamer/Syling-Tracker/issues/112): an error lua triggered by quests with tags.

##### Cataclysm

###### FIXES

- Fixed [ticket #113](https://github.com/Skamer/Syling-Tracker/issues/113): the minimize button on tracker and content headers weren't visible.

---

## 2.5.4

###### FIXES

- In Mythic +, the percentage value will now redisplay a precise value.

---

## 2.5.3

##### Cataclysm

###### FIXES

- Trying a fix for [ticket #110](https://github.com/Skamer/Syling-Tracker/issues/110) : the auto quests were not working.

---

## 2.5.2

- Updated the addon internal api.

---

## 2.5.1

##### Cataclysm

###### FIXES

- Fixed [ticket #109](https://github.com/Skamer/Syling-Tracker/issues/109) : an error lua with tag.

---

## 2.5.0

- Restructured the addon to be able handling multiple game versions.
- The addon now supports Classic Vanilla and Cataclysm (lot of work remain to be done but the base features should be here and working).

###### FIXES

- Fixed the context menu action "Show Details" for the quests.

---

## 2.4.5

###### FIXES

- Fixed an issue where the timer of some events isn't updated.

---

## 2.4.4

###### FIXES

- Fixed an issue where the delve content isn't removed after leaving it.

---

## 2.4.3

###### FIXES

- Fixed a case where an error is triggered when accepting a quest.
- Fixed an error lua in the options when selecting the tracker category.

---

## 2.4.2

###### NEW

- Added a way for changing the tracker size from the options.

###### FIXES

- Fixed an issue where the resizer isn't displayed when the tracker is unlocked after a loading.

---

## 2.4.1

- Finished the status bar for UIWidgets.

---

## 2.4.0

###### NEW

- Added the support of 4th affix for mythic +.
- Added the textures for The War Within dungeons.
- Added a new option for setting an offset for the position of tracker scrollbar.
- Added a new option for using the tracker height for the height of tracker scrollbar.
- Added a new option for changing the background and border for the item bar.
- Added a new option for changing the position of tracker minimize button.
- Added [ticket #90](https://github.com/Skamer/Syling-Tracker/issues/90) : the visibility rules for the item bar in the options.

###### CHANGES

- Reduced the size for item icon.
- Redesigned the sliders in the options.
- In the options, the settings concerning a position or a location will now use a new widget.
- In the options, the value of setting controls will now be sync.

###### FIXES

- Fixed an issue where sometimes the tracker will change its position when navigating in the options.
- Fixed an issue where the items in the item bar weren't in the correct location after locked the item bar.
- Fixed an issue where the world quest items and task items were not added in the item bar.
- Fixed a visual bug caused by POI buttons when scrolling the tracker.
- In the options, fixed an issue where the setting controls executed their callbacks without user events.

---

## 2.3.1

###### NEW

- Added TomTom integration as experimental feature (can be enabled from the options).

---

## 2.3.0

- Update the POI Buttons.

---

## 2.2.1

###### FIXES

- Fixed errors due a missing api function on wow live version.

---

## 2.2.0

###### NEW

- The Delve (new content from The War Within) is now fully supported.

###### FIXES

- Fixed an error lua sometimes triggered by tasks and causing the addon to be broken.
- Fixed the border which wasn't displayed when it should be for the scenario.

---

## 2.1.5

###### FIXES

- Fixed an issue where in some condition the quest distance updater could be run multiple times.

---

## 2.1.4

###### FIXES

- Fixed again an issue where the Blizzard objective tracker was displayed when not intended.

---

## 2.1.3

###### FIXES

- Fixed the Dungeon, Keystone (Mythic +) and Scenario were broken due by an api changes.

---

## 2.1.2

###### NEW

- Added an option for changing the anchor where the tracker is relatively positioned (by default: "BOTTOMLEFT").

###### FIXES

- Fixed an error was triggered when an auto quest was present at first loading.
- Fixed an error was triggered when an auto quest was clicked.

---

## 2.1.1

- Reupdate the toc number.

###### FIXES

- Fixed an issue where the Blizzard objective tracker was displayed when not intended.
- Testing a fix for an issue where there is sometimes a delay for displaying the context menu background.
- Testing a fix for an issue where there is sometimes a delay for displaying the thumb of sliders in the options.

---

## 2.1.0

- Updated for The War Within

---

## 2.0.8

- Bumped the toc version for 10.2.6

###### FIXES

- Fixed [ticket #89](https://github.com/Skamer/Syling-Tracker/issues/89) : an error lua at start.

---

## 2.0.7

- Bumped the toc version for 10.2.5

###### FIXES

- Fixed the ColorPicker for options.

---

## 2.0.6

###### FIXES

- Fixed an issue where the world quests wasn't removed when the player teleport out of the zone.
- Fixed an issue where the achievements wasn't updated.

---

## 2.0.5

###### NEW

- Added new slash commands: 'tshow' and 'resetpos'.

###### FIXES

- Fixed an case where sometimes the quests wasn't added in the right category.

---

## 2.0.4

###### NEW

- Added an option for hiding the minimize button for trackers.
- Added an option for disabling the quest POIs.
- Added options for changing the background, border and name colors for dungeon quests, raid quests and legendary quests.

###### FIXES

- Fixed an issue where the color picker wasn't loaded with the right color.
- Fixed an issue where the icon of expandable section wasn't correct at the first time.
- Fixed an issue where the mythic + timer could be reseted when the player leaves then re-enters in the instance.
- Fixed performance issue after a mythic + is finished.

---

## 2.0.3

- Re-added the death counter for the mythic +.
- The timers will now be updated every 0.5s (instead to be every frame) for reducing performance cost.

###### FIXES

- Fixed a case where an error is triggered in the options with the font settings.
- Fixed [ticket #81](https://github.com/Skamer/Syling-Tracker/issues/81) : an "script too long" error triggered during a Mythic +.

---

## 2.0.2

- Re-added the slash commands for tracker and item bar.

---

## 2.0.1

- Left clicking on the quest will open again the quest log for this one.
- The distance updater for quests will be disabled while the player is in instance.

###### FIXES

- Fixed a case where the text of objectives wasn't wrapped when using with some fonts and font sizes.

---

## 2.0.0

Welcome to the v2. The addon has been rewritten from scratch with a new core.

###### NEW

- New contents: Collections, Recipe Tracker and Activities.
- Implemented POI icons.
- The Item Bar has been completely redevelopped. The row count, column count, item size, orientation, padding and margin can be changed from the options.
- The Mythic + module has been redone : new visual, and now supports the addon Mythic Dungeon Tools for displaying the pull percent.
- The trackers can now be minimized from a button.
- The contents can now be minimized.
- The tracker can be automatically hidden if no content is inside.
- Partial support of Widgets
- The scenario now display widgets if needed : this should display the timer of some events.
- Lot of new options have been added.

###### CHANGES

- Some tuning has been done in the visual for various elements.
