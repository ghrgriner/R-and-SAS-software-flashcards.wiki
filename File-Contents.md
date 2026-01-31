# Trademark Notice
SAS® is a registered trademarks of SAS Institute Inc. This repository is not affiliated with, endorsed by, or sponsored by SAS Institute Inc.

# Card Types

A given note in Anki flashcard software can create different types of cards. Every row in the txt file in this repository generates an Anki note. Each note makes two card types (`SASCard` and `RCard`). The `RCard` type is for studying only R (i.e., the back side gives the answer with respect to the R language). The `SASCard` type is for studying only the SAS language. Users could of course modify one of these card types and show the answers for both languages on the back.  

# Filter To Use
The deck should be filtered for use, by either `card:Rcard tag:R_include` or `card:SASCard tag:SAS_include`. This is because (1) not all questions apply to both card types, and (2) even if the question is applicable, I might not have written the answer or cleaned it up enough to share. Generally, the cards of type `SASCard` are mostly complete.

# File Contents

The file is tab-delimited. All fields are quoted with `"`.

The fields in the file are as follows:

* **Note_Id**: the string `'DS'` and then a unique (random) 6 digit number
* **Prompt**: If `SAS_Show_Prompt == 'Y'`, this will be the first field displayed on `SASCard` card types.
* **Prompt_Raw**: The raw text version of `Prompt` (not in Anki deck)
* **SAS_Show_Prompt**: `'Y'` or `''`. If `'Y'` then `Prompt` will be the first field on the front of the card (for `SASCard` card types). If `''`, it's not displayed. This occurs if `Prompt` contains syntax specific to R. When that happens, the question has been rewritten in a more relevant manner (or been replaced by a related question) and put in `SAS_Prompt`. Sometimes `Prompt` is shown and `SAS_Prompt` is not empty (and therefore also shown).
* **SAS_Prompt**: If non-missing, this is displayed on the front of the card either in place of or below `Prompt` on cards of type `SASCard`.
* **SAS_Prompt_Raw**: The raw text version of `SAS_Prompt` (not in Anki deck)
* **SAS1**: The first answer displayed on cards of type `SASCard`
* **SAS1_Raw**: The raw text version of `SAS1` (not in Anki deck)
* **SAS2**: The second answer displayed (if not missing) on cards of type `SASCard`. This is used only if `SAS1` becomes too long.
* **SAS2_Raw**: The raw text version of `SAS2` (not in Anki deck)
* **SAS_Cat**: Takes values: `'base'` (n=173), `'base_internal'` (n=5), `'macro'` (n=20), `'ods'` (n=13), `'plot'` (n=3), `'stat'` (n=21), `'stat_internal'` (n=1), `'XTBD'` (n=1), `'XX'` (n=22).  This categorizes the card. Cards where the category contains 'internal' or starts with 'X' have the fields on the back set to empty and do not have the 'SAS_include' tag set. For all cards, a tag is added to the note of the form: `'SAS_' + [value of this variable]`. This is not displayed.
* **R_Prompt**: If non-missing, this will be the second field on the front of cards of type `RCard`.
* **R_Prompt_Raw**: The raw text version of `R_Prompt` (not in Anki deck)
* **R1**: The first answer displayed on cards of type `RCard`
* **R1_Raw**: The raw text version of `R1` (not in Anki deck)
* **R2**: The second answer displayed (if not missing) on cards of type `RCard`. This is used only if `R1` becomes too long.
* **R2_Raw**: The raw text version of `R2` (not in Anki deck)
* **R_Cat**: Takes values: 'base' (n=122), 'base_low' (n=5), 'plot' (n=5), 'stat' (n=24), 'tidy' (n=39), 'XD' (n=4), 'XS' (n=50), 'XTBD_display' (n=10). The 'XD' cards are where the (suppressed) answer had been duplicated on other cards, and the 'XS' category are questions specific to the SAS language. Cards where the category starts with 'X' have the fields on the back set to empty and do not have the 'R_include' tag set. For all cards, a tag is added to the note of the form: `'R_' + [value of this variable]`. This is not displayed.
* **R_vs_SAS**: This field is only for special points of emphasis and is rarely populated (n=7). For example, both languages store dates as numbers, but the origin day 0 differs. This field is on the back of both card types.
* **R_vs_SAS_Raw**: The raw text version of `R_vs_SAS` (not in Anki deck)
* **Tags**: The [tags](https://docs.ankiweb.net/searching.html#tags-decks-cards-and-notes) for the notes. Cards with the answer populated will have tag `R_include` and/or `SAS_include`, depending on the card type. Two additional tags based on the `SAS_Cat` and `R_Cat` variables are then added, as described in the bullets above.

# Raw Fields
The fields `Prompt`, `SAS_Prompt`, `SAS1`, `SAS2`, `R_Prompt`, `R1`, `R2`, and `R_vs_SAS` are formatted as HTML. Users who want to inspect the file contents in a spreadsheet will likely prefer to work with the raw text version of these fields. The general idea is that raw text enclosed by backticks is assigned a CSS class using a FONT tag, with `` \` `` used for a literal backtick. A few other characters are also converted to their HTML variants that start with `&`. (Some of these conversions probably aren't necessary, but they're done.)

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
