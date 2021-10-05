# Color usage
- `--darkgray` is used for most backgrounds. 
- `--gray` is used for hovered items placed on `--darkgray`, to provide feedback that indicates that the page is responsive.
- `--lightgray` is used for hovered items placed on `--gray`, also to provide feedback. 
- `--lightergray` is used for some text, mostly disabled menu items. (This color has not been implemented yet. Its HEX value is `#9aa0a6`.)
- `--paleblue` is used for activated text and icons, like enabled options or focused input fields. (The use of "blue" in the name may change in the future, as the other Workspace products do not use blue.)
    - `--pale-icons` is the filter for picture or SVG icons to achieve something close to `--paleblue`.
- `--ripple` is used around things are in `--paleblue`. 

# Plans
These plans are in approximately the order that I want to work on them. They will be moved to the Issues tab eventually, because they don’t really belong here do they?
- **Scrollbars.** In Firefox, the Table of Contents scrollbar is white and I do need to change that (thankfully it auto-hides). In Chromium browsers, the scrollbar thumbs stand out too much on a dark background. 
- **Formatting.** The code is not very well laid out, and I want to improve this as the stylesheet expands.
- **Sheets and Slides.** I want to support them eventually, using their respective accent colors. 
- **Icons.** Currently, the icons are unchanged from the original - SVGs. Unfortunately this is not great for color customization. The workaround in use is CSS filters, which so far, have not made the icons actually "pale blue" `#8AB4F8` but rather `#8AB6F8`. A better solution would use the material icons font, or use an altered version of the SVG with correct colors.