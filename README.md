# PiP No Icons Google Meet

A Chrome extension that strips Google Meet's floating (picture-in-picture) window down to faces. Main use case? Position the participant strip just underneath your camera bezel. When you speak, you naturally look at their faces, and that means looking into the camera. The people in the call see you making eye contact.

See it at [raabsolutely.github.io/pip-no-icons-google-meet](https://raabsolutely.github.io/pip-no-icons-google-meet/).

- Control bar, Gemini button, mic icons, and tile menus are hidden.
- Banners above the faces, such as "… (Presenting)", are hidden too.
- The faces fill the window at any size, with no empty margin at the side and no one cut off when the window is short.
- Hover over the window and Meet's own controls fade in at the bottom.
- Hover over a tile to see the person's name.
- The main Meet page is untouched.

Works in the Google Meet app (the one installed from Chrome) and in meet.google.com tabs.

## Install

The extension isn't in the Chrome Web Store, so you install it by hand using Chrome's Developer mode. On a work laptop, IT may have turned Developer mode off. If **Load unpacked** is missing or greyed out, that's why, and only your IT team can change it.

1. Download `pip-no-icons-google-meet.zip` from the [latest release](../../releases/latest).
2. Unzip it somewhere it can stay, for example your Documents folder. Chrome loads the extension from this folder, so don't delete it.
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and pick the unzipped `pip-no-icons-google-meet` folder.

If you use several Chrome profiles, install it in the profile your Meet app opens with.

## Use

1. In a call, click **More options** (three dots), then **Open picture-in-picture mode**.
2. Drag the window's edge to shrink it to a strip.
3. Hover to get the controls back.
4. Press **Ctrl+Option+P** to switch between the strip and Meet in full screen. It works while the Meet window or the strip has focus.

## Update

The extension doesn't update itself. When Google changes Meet, hidden parts can reappear until a new version is out. To update, download the new zip, replace the old folder with the new one, then click the reload icon on the extension's card in `chrome://extensions`.

## Limits

- Chrome's own title bar (meet.google.com and the window buttons) belongs to the browser and can't be removed.
- The extension targets Meet's internal element IDs. When Google changes them, parts of the window will reappear until the extension is updated.
- It only changes how the floating window looks. It reads no data and sends nothing anywhere.

## Licence

Open source under the [MIT licence](LICENSE). Fork it, change it, and share your own version.
