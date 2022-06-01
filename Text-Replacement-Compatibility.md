# Writing Gui Files for Text Replacers

One of the main problems for text replacement and gui is that vanilla files rely on using the UI functions for localization by placing them directly in the gui files.

![](https://i.imgur.com/BQfgu8J.png)

The best way to fix this issue in your mods is to replace those functions with localization keys. Localization keys can be directly replaced without the text replacer having to edit your ui files directly.

![](https://i.imgur.com/Qg40m54.png)

All you will need to do after that is to set up a loc file under `localization/english/UNIUI` (or another folder). File names should end with `_l_english.yml` and be formatted to UTF-8 BOM. The top line in the file should be `l_english:`

_english can be replaced for each language you will support_

The text for the loc keys can then directly use the same UI functions text as before. `LOC_KEY: "[UIfunctions]"`

![](https://i.imgur.com/e9Ch830.png)

# Text Replacing in UNIUI

Text replacement is simple with UniUI all loc keys were moved to the folder `UNIUI` and can be replaced by copying the files and placing the files under the similar folder structure `localization/english/replace/UNIUI`

_english can be replaced for each language you will support_

From there you can use the similar datatypes to achieve new text results.

![](https://i.imgur.com/pmmCuLS.png)

![](https://media.discordapp.net/attachments/913140586079486134/916805190596833351/unknown.png)