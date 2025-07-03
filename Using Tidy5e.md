# Sheet Configuration Guide

Get started with Tidy5e sheets in one of three ways:
1. [Change a specific sheet](https://github.com/kgar/foundry-vtt-tidy-5e-sheets/wiki/Using-Tidy5e#change-an-existing-sheet-to-tidy)
2. [Set Tidy as the default for a specific sheet type](https://github.com/kgar/foundry-vtt-tidy-5e-sheets/wiki/Using-Tidy5e#set-the-default-for-a-specific-sheet-type)
3. [Set Tidy as the default for all your sheets](https://github.com/kgar/foundry-vtt-tidy-5e-sheets/wiki/Using-Tidy5e#set-the-default-for-all-sheets)

## Change an Existing Sheet to Tidy

If you have any sheet open and want to switch it to use Tidy, this is the quickest route. You're working directly with that specific document's sheet configuration.

- Look for the vertical three-dot menu button at the top of your sheet - you'll see "Toggle Controls" when you hover over it.
- Click the three-dot menu and look for the gear icon and "Configure Sheet" option.
- In the Sheet Configuration modal that opens, use the "This Sheet" dropdown menu to choose the Tidy sheet you'd like to use, like like "Tidy5e Character Sheet" for actors or "Tidy5e Item Sheet" for items
- Press Save and you've changed the sheet for that specific document.

![How to change actor sheet to Tidy](https://i.imgur.com/H5ryYJv.gif)

![How to change item sheet to Tidy](https://i.imgur.com/ZJ5vfVm.gif)

> [!NOTE]
> Note that "Tidy5e Classic" options are being phased out soon. 


## Set the Default for a Specific Sheet Type

To update all new sheets of a particular type to automatically use Tidy, you'll need to change the defaults. You can change a docment type default sheet the same way as changing an individual sheet.

- Look for the vertical three-dot menu button at the top of your sheet - you'll see "Toggle Controls" when you hover over it.
- Click the three-dot menu and look for the gear icon and "Configure Sheet" option.
- In the Sheet Configuration modal that opens, use the "Default Sheet" dropdown menu to choose the Tidy sheet you'd like to use, like like "Tidy5e Character Sheet" for actors or "Tidy5e Item Sheet" for items
- Press Save. Now any new sheets of this document type will use Tidy automatically.

![Setting defaults from any sheet](https://i.imgur.com/RM7wJ5h.gif)

This method is convenient because it sets the default for whatever type of document you're currently viewing. If you're on a character sheet, it sets the character default. If you're on an item sheet, it sets the item default.

## Set the Default for All Sheets

### Through Tidy's Settings Menu

- Navigate to Foundry's Game Settings, then press Configure Settings.
- Open the "Tidy 5e Sheets" option in the sidebar.
- Press the "Set Tidy as Default Sheet" button.
- Select any or all the sheets you'd like to change to Tidy sheets, including PCs, NPCs, Items, Facilities, and more.

![Setting defaults through Tidy settings](https://i.imgur.com/luLu4Zv.gif)

> [!NOTE]
> As of version 10.2.1, this bulk setting defaults to the Classic sheet since the newer Quadrone sheets are still in beta, but that'll probably change once Quadrone is fully released. Confirm your choices and accept the reload when prompted.

### Using Foundry's Core Settings

- Navigate to Foundry's Game Settings, then press Configure Settings.
- Stay in the "Core" option in the sidebar, which is selected by default.
- Scroll down until you find "Configure Default Sheets". 
- This opens up a more detailed interface where you can set defaults for different document types. Tidy provides sheets for the Actors (characters, NPCs, vehicles, groups) and Items sections.
- Select any or all the sheets you'd like to change to Tidy sheets, including PCs, NPCs, Items, Facilities, and more.

![Setting defaults through core settings](https://i.imgur.com/JT46hRM.gif)

---

## What Works Best?

Foundry's Core Settings approach gives you the most granular control over exactly which sheets you want to use. The Tidy Settings menu is faster for bulk changes across multiple document types. The individual sheet method works well when you're already working with a specific type and want to set the default for just that category.

Most people find success starting with the individual sheet method to test things out, then using either the Tidy settings menu for quick bulk changes or the core settings for precise control. If you run into any issues switching between sheet types, remember that you can always go back through the same configuration menus to change things again - nothing here is permanent.

> [!IMPORTANT]
> Remember that Foundry's "This Sheet" setting affects just the document (item, actor) you have open, while "Default Sheet" affects all new documents of that type going forward.
