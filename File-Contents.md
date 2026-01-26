The fields in the file are as follows:

* **Note_Id**: the string `'DS'` and then a unique (random) 6 digit number
* **Prompt**: If `SAS_Show_Prompt == 'Y'`, this will be the first field displayed on `SASCard` card types.
<li><b>SAS_Show_Prompt</b>: `'Y'` or `''`. If `'Y'` then `Prompt` will be the first field on the front of the card (for `SASCard` card types). If `''`, it's not displayed. This occurs if `Prompt` contains syntax specific to R. When that happens, the question has been rewritten in a more relevant manner (or been replaced by a related question) and put in `SAS_Prompt`. Sometimes `Prompt` is shown and `SAS_Prompt` is not empty (and therefore also shown).</li>
<li><b>SAS_Prompt</b>: If non-missing, this will be the second field on the front of the card.</li>
<li><b>SAS1</b>: The first answer displayed on cards of type `SASCard`</li>
<li><b>SAS2</b>: The second answer displayed (if not missing) on cards of type `SASCard`. This is used only if `SAS1` becomes too long.</li>
<li><b>SAS_Cat</b>: Takes values: `'base'`, `'base_low'`, `'macro'`, `'ods'`, `'plot'`, `'stat'`.  This categorizes the card. A tag is added to the note of the form: `'SAS_' + [value of this variable]`. This is not displayed.</li>
</ul>