# Trademark Notice
SAS® is a registered trademarks of SAS Institute Inc. This repository is not affiliated with, endorsed by, or sponsored by SAS Institute Inc.

# Card Types

A given note in Anki flashcard software can create different types of cards. Every row in the txt file in this repository generates an Anki note. Each note makes two card types (`SASCard` and `RCard`). The `RCard` type is for studying only R (i.e., the back side gives the answer with respect to the R language). The `SASCard` type is for studying only the SAS language. Users could of course modify one of these card types and show the answers for both languages on the back.

The deck available on AnkiWeb also has a note type `DSPL_Notice` and a card type `NoticeCard`. These contain the generated copyright and permission notices for the four relevant R packages released under a MIT license. However, in this repository, the generated notices are in the LICENSE.txt file. See that file for further details. 

# Filter To Use
The deck should be filtered for use, by either `card:Rcard tag:R_include` or `card:SASCard tag:SAS_include`. Alternatively, users can suspend cards where `(card:Rcard -tag:R_include) OR (card:SASCard -tag:SAS_include)`. This is because (1) not all questions apply to both card types, and (2) even if the question is applicable, I might not have written the answer or cleaned it up enough to share. Generally, the cards of type `SASCard` are mostly complete. Of course, also read the card types of type `NoticeCard` if using the deck from AnkiWeb.

# Additional Details

* The deck covers programming but isn't meant to be a review of statistics. For example, there is a question asking which procedure runs a proportional hazards model, but no question asking what the assumptions of a proportional hazard model are.
* Users may find it annoying that even cards of type `RCard` use the term 'data set' in the prompt when 'data frame' is probably more appropriate. I didn't want to deal with making two sets of prompts where 'data set' vs 'data frame' was the only difference, and I decided 'set' was a vague enough term that I didn't mind (in my own mind) converting this to 'data frame or tibble, as appropriate' when reading the R cards.
* Some of the questions are rather unimportant memorization questions, e.g., giving the functions for converting a string to upper case or lower case. If one forgets the answers, it's easy enough to find the answer through a simple web search or maybe autocomplete in your IDE. I might try to improve the tagging for these in the future. At least for now, `R_Cat == 'string'` are string processing functions that I think are unimportant.
* The formatting is sometimes inconsistent. For the most part, syntax from the SAS software itself (function names, statements, etc.) is in capital letters, and dataset names / variable names are in lower case. Code examples are given a CSS style of 'dscode'. Large blocks of code use the same capitalization conventions (although I tend to use lower-case when writing actual programs). Each line is given this CSS class separately. Users can modify the appearance of this style in the usual manner in Anki.
* The abbreviation 'TBD' is often used in the notes to indicate places where I would like to add more information or am unsure of some functionality. However, I might never add the information.
* There are a couple notes where I have marked my own thoughts with my initials `RG:`. I'll change this to something more clear in the future.
* There are some code snippets where I omit the `DATA=input_set` option from a PROC call. I wouldn't recommend this in practice.
* Sometimes I repeat information on one note that I also have on another note in order to provide the whole picture but also keep the card simple enough to review. In this case, the paragraph is marked with a preceding '†' and I don't consider the marked paragraph part of the card answer. Sometimes I add information to a card that is useful but that I don't consider part of the 
card answer that is on no other card. These paragraphs are marked with a preceding '°'.
* The deck is randomly sorted. I might assign a meaningful order in the future.
* SAS Institute offers various trainings and certifications for SAS Programming. I don't know to what extent the contents of this deck overlaps with those trainings. This deck is not designed to match any course syllabus they offer.

# File Contents

The file is tab-delimited. All fields are quoted with `"`.

The fields in the file are as follows:

* **Note_Id**: the string `'DS'` and then a unique (random) 6 digit number
* **Prompt**: If `SAS_Show_Prompt == 'Y'`, this will be the first field displayed on `SASCard` card types.
* **Prompt_Raw**: The raw text version of `Prompt` (not in Anki deck)
* **SAS_Show_Prompt**: `'Y'` or `''`. If `''`, then `Prompt` is not displayed on the front of `SASCard` card types. This occurs if `Prompt` contains R syntax or R-specific topics. When that happens and when possible, the question has been rewritten in a more relevant manner (or been replaced by a related question) and put in `SAS_Prompt`.
* **SAS_Prompt**: If non-missing, this is displayed on the front of the card either in place of or below `Prompt` on cards of type `SASCard`.
* **SAS_Prompt_Raw**: The raw text version of `SAS_Prompt` (not in Anki deck)
* **SAS1**: The first answer displayed on cards of type `SASCard`
* **SAS1_Raw**: The raw text version of `SAS1` (not in Anki deck)
* **SAS2**: The second answer displayed (if not missing) on cards of type `SASCard`. This is used only if `SAS1` becomes too long.
* **SAS2_Raw**: The raw text version of `SAS2` (not in Anki deck)
* **SAS_Refs**: References cited (if applicable) in `SAS1` and `SAS2`.
* **SAS_Refs_Raw**: The raw text version of `SAS_Refs` (not in Anki deck)
* **SAS_Cat**: Takes values: 'base' (n=178), 'base_internal' (n=5), 'macro' (n=20), 'ods' (n=13), 'plot' (n=3), 'stat' (n=26), 'stat_internal' (n=1), 'XTBD' (n=3), 'XX' (n=90).  This categorizes the card. Cards where the category contains 'internal' or starts with 'X' have the fields on the back set to empty and do not have the 'SAS_include' tag set. For all cards, a tag is added to the note of the form: `'SAS_' + [value of this variable]`. This is not displayed.
* **R_Prompt**: If non-missing, this will be the second field on the front of cards of type `RCard`.
* **R_Prompt_Raw**: The raw text version of `R_Prompt` (not in Anki deck)
* **R1**: The first answer displayed on cards of type `RCard`
* **R1_Raw**: The raw text version of `R1` (not in Anki deck)
* **R2**: The second answer displayed (if not missing) on cards of type `RCard`. This is used only if `R1` becomes too long.
* **R2_Raw**: The raw text version of `R2` (not in Anki deck)
* **R_Refs**: References cited or source of the information in `R1` and `R2`. This is typically a line with a citation followed by a line giving a more detailed location, like the name of the vignette or man page with the information. Man pages are cited as just `?topic`, since that's the syntax to load the page (as long as the package with the topic has its namespace loaded).
* **R_Refs_Raw**: The raw text version of `R_Refs` (not in Anki deck)
* **R_Cat**: Takes values: 'base' (n=120), 'base_low' (n=4), 'datatime' (n=13), 'datetime_low' (n=2), 'df' (n=25), 'df_internal' (n=1), 'meta' (n=15), 'plot' (n=5), 'stat' (n=27), 'string' (n=14), 'tidy' (n=4), 'tidy_df' (n=43), 'XD' (n=5), 'XS' (n=51), 'XTBD_display' (n=10). The 'XD' cards are where the (suppressed) answer had been duplicated on other cards, and the 'XS' category are questions specific to the SAS language. Cards where the category starts with 'X' have the fields on the back set to empty and do not have the 'R_include' tag set. For all cards, a tag is added to the note of the form: `'R_' + [value of this variable]`. This is not displayed.
* **R_vs_SAS**: This field is only for special points of emphasis and is rarely populated (n=7). For example, both languages store dates as numbers, but the origin day 0 differs. This field is on the back of both card types.
* **R_vs_SAS_Raw**: The raw text version of `R_vs_SAS` (not in Anki deck)
* **Tags**: The [tags](https://docs.ankiweb.net/searching.html#tags-decks-cards-and-notes) for the notes. Cards with the answer populated will have tag `R_include` and/or `SAS_include`, depending on the card type. Two additional tags based on the `SAS_Cat` and `R_Cat` variables are then added, as described in the bullets above.

# Raw Fields
The fields `Prompt`, `SAS_Prompt`, `SAS1`, `SAS2`, `SAS_Refs`, `R_Prompt`, `R1`, `R2`,and `R_vs_SAS` are formatted as HTML. Users who want to inspect the file contents in a spreadsheet will likely prefer to work with the raw text version of these fields. The general idea is that raw text enclosed by backticks is assigned a CSS class using a FONT tag, with `` \` `` used for a literal backtick. A few other characters are also converted to their HTML variants that start with `&`. (Some of these conversions probably aren't necessary, but they're done.)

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

The `SAS_Refs_Raw` field also contains some strings starting with `'SAS_REF_'`. These are replaced by the full citation in the `SAS_Refs` field.