# Trademark Notice
SAS® is a registered trademarks of SAS Institute Inc. This repository is not affiliated with, endorsed by, or sponsored by SAS Institute Inc.

# Card Types

A given note in Anki flashcard software can create different types of cards. Every row in the txt file in this repository generates an Anki note. Each note currently makes only one card type (`SASCard`). This card type has a programming question on the front (the `Prompt` and/or `SAS_Prompt` fields). The back of the card is the answer to the question with respect to the SAS® programming language / statistical environment (the `SAS1` and (perhaps) `SAS2` fields). In the future, more fields and card types may be added (`RCard`, `PyCard`). 

# File Contents

The file is tab-delimited. All fields are quoted with `"`.

The fields in the file are as follows:

* **Note_Id**: the string `'DS'` and then a unique (random) 6 digit number
* **Prompt**: If `SAS_Show_Prompt == 'Y'`, this will be the first field displayed on `SASCard` card types.
* **Prompt_Raw**: The raw text version of `Prompt` (not in Anki deck)
* **SAS_Show_Prompt**: `'Y'` or `''`. If `'Y'` then `Prompt` will be the first field on the front of the card (for `SASCard` card types). If `''`, it's not displayed. This occurs if `Prompt` contains syntax specific to R. When that happens, the question has been rewritten in a more relevant manner (or been replaced by a related question) and put in `SAS_Prompt`. Sometimes `Prompt` is shown and `SAS_Prompt` is not empty (and therefore also shown).
* **SAS_Prompt**: If non-missing, this is displayed on the front of the card either in place of or below `Prompt`.
* **SAS_Prompt_Raw**: The raw text version of `SAS_Prompt` (not in Anki deck)
* **SAS1**: The first answer displayed on cards of type `SASCard`
* **SAS1_Raw**: The raw text version of `SAS1` (not in Anki deck)
* **SAS2**: The second answer displayed (if not missing) on cards of type `SASCard`. This is used only if `SAS1` becomes too long.
* **SAS2_Raw**: The raw text version of `SAS2` (not in Anki deck)
* **SAS_Cat**: Takes values: `'base'` (n=169), `'macro'` (n=20), `'ods'` (n=13), `'plot'` (n=3), `'stat'` (n=20).  This categorizes the card. A tag is added to the note of the form: `'SAS_' + [value of this variable]`. This is not displayed.
* **SAS_Tags**: The [tags](https://docs.ankiweb.net/searching.html#tags-decks-cards-and-notes) for the notes, constructed as described in the previous bullet.

# Raw Fields
The fields `Prompt`, `SAS_Prompt`, `SAS1`, and `SAS2` are formatted as HTML. Users who want to inspect the file contents in a spreadsheet will likely prefer to work with the raw text version of these fields. The general idea is that raw text enclosed by backticks is assigned a CSS class using a FONT tag, with `` \` `` used for a literal backtick. A few other characters are also converted to their HTML variants that start with `&`. (Some of these conversions probably aren't necessary, but they're done.)

To be precise, the mapping from raw text to HTML is:
* `` \` `` to placeholder (ASCII form field)
* `&` to `&amp;`
* `<` to `&lt;`
* `>` to `&gt;`
* `"` to `&quot;`
* `'` to `&apos;`
* newline to `<br>`
* `` `text` `` to ``<font class=dscode>text</font>``
* placeholder to `` ` ``
