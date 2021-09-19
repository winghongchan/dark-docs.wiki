# Color usage
- `--darkgray` is used for backgrounds - all backgrounds. (The use of the lighter shade in the expanded side panel items is being decided)
- `--gray` is used for hovered items, to indicate that the page is responsive.
- `--paleblue` is used for activated text and icons, like enabled options or focused input fields. `--pale-icons` is the filter for picture or SVG icons to achieve something close to `--paleblue` - but not exactly. Check the last item in the plans. (The use of "blue" in the name may change in the future, as the other Workspace products do not use blue.)
- `--ripple` is used around things are in `--paleblue`. 

# Plans
These plans are in approximately the order that I want to work on them.
- **Scrollbars.** In Firefox, the Table of Contents scrollbar is white and I do need to change that (thankfully it auto-hides). In Chromium browsers, the scrollbar thumbs stand out too much on a dark background. 
- **Automatic theme changing.** This CSS will remain dark regardless of browser or computer settings, so it must be disabled manually in the browser extension settings. It may be handy for the theme to turn itself off when the device is in light mode.
- **Formatting.** The code is not very well laid out, and I want to improve this as the stylesheet expands.
- **Sheets and Slides.** I want to support them eventually, using their respective accent colors. 
- **Icons.** Currently, the icons are unchanged from the original - SVGs. Unfortunately this is not great for color customization. Given the time I might replace these with text using the Material Icons font, so they can be colored more accurately. The workaround in use is CSS filters, which so far, have not made the icons actually "pale blue" `#8AB4F8` but rather `#8AB6F8`.