You can navigate to the Dictionary tab from the [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) by clicking on the section titled “Dictionary” in the left-hand sidebar, as indicated in the photo below by the arrow. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_1.png)

MiDRF comes preloaded with a pronunciation dictionary based on the 0.7b version of the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict) with additional words and pronunciations added or updated by the MiDRF Team. Using a different dictionary is possible, but requires modifying the project source code, so if you would like to do so, you will likely require the assistance of a programmer or IT specialist. 

> [!NOTE] 
> The pronunciation dictionary does allow words with the same orthographic spelling to have multiple entries with different phonemic pronunciations, as shown in the example below. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_2.png) 


# Adding, editing, and deleting words 

Click on the “Add Word” button at the bottom of the Dictionary page to add your own words to the pronunciation dictionary. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_2.png) 

This will open the “Add a Word” window which has two text fields and a toggle button. The “Word” text field is for the orthographic spelling of the word that is used in [transcripts](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#correcting-diary-transcripts). The “Phonemes” text field is for the pronunciation of the word using the [ARPAbet phoneme set](http://www.speech.cs.cmu.edu/cgi-bin/cmudict#phones). The toggle button allows you to set a word’s status to “Enabled” and be recognized as a valid word by the [Transcription Checker](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#validating-corrected-transcripts) or “Disabled” and not be recognized as a valid word by the [Transcription Checker](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#validating-corrected-transcripts). 

> [!NOTE] 
> MiDRF requires the text in the "Phonemes” field to use the ARPAbet phoneme set with lexical stress indicated for all vowels. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_3.png) 

Editing the spelling, pronunciation, or enabled status of an already existing word can be done by clicking on the green pencil icon in the rightmost column, which will open the “Edit Word” window. Using the “Edit Word” window follows the same procedures as the “Add a Word” window. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_4.png) 

You can also change the enabled status of a word by clicking the respective checkbox for that word in the “Enabled?” column.  

> [!NOTE] 
> Words that are not enabled will be hidden from view unless the “Show Hidden” toggle in the top right is set to “On”. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_5.png) 

Words can be deleted from the pronunciation dictionary by clicking on the red trashcan icon in the rightmost column. This will open the “Delete Word” window, which asks you to confirm that you would like to delete the word from the dictionary. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_6.png) 


# Searching words 

The Search bar at the top of the Dictionary page can be used to search for words by their orthographic spelling. 

> [!NOTE] 
> The Dictionary Search bar cannot be used to find words by their phonemic pronunciation. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_7.png) 

# Uploading and downloading dictionaries  

The ability to upload custom dictionary files to MiDRF is planned to be implemented in future versions of MiDRF. 

To download your MiDRF dictionary as a `.txt` file, click the Download button at the bottom of the Dictionary page. Every word in the dictionary will have its own line in the resulting `.txt` file, with the spelling in all capital letters, two spaces, and the pronunciation of the word in ARPAbet phonemes separated by spaces: 

> <pre> EXAMPLE  IH0 G Z AE1 M P AH0 L </pre>

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/dictionary_tab_images/UTDT_8.png)

 

 