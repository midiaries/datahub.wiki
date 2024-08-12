You can navigate to the Transcriptions tab from the [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) by clicking on the section titled “Transcriptions” in the left-hand sidebar, as indicated in the photo below by the arrow. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_1.png)

The Transcriptions tab provides a place to view and manage the transcripts that are in your database in one centralized view. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_2.png) 

# Navigating the Transcriptions tab

The top navigation bar provides multiple options for filtering your transcripts: 

* The “Filter” search bar allows you to filter the transcripts shown by [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid) or date 

* The “Comp Only” checkbox allows you to display only the transcripts from [Diaries](https://github.com/midiaries/datahub/wiki/Glossary#diary) that have their [Editing Status](https://github.com/midiaries/datahub/wiki/Glossary#editing-status) set to “Completed” in their [Diary Details](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#diary-details)

* The “Show Locked” checkbox allows you to see transcripts that have been set to “Locked” in the Transcriptions tab

* The “Show Hidden” checkbox allows you to see transcripts that have been set to “Hide” in the Transcriptions tab 

> [!NOTE] 
> The “Hidden” status in the [Diaries tab](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab) is different from the “Hide” status in the Transcriptions tab. Diaries that are set to “Hidden” will still appear in the Transcriptions tab unless they are also set to “Hide” in the Transcriptions tab 

# Transcription tab columns

## S

The leftmost column titled “S” provides a quick glance of a transcript’s status, with two sub-columns of symbols.  

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_3.png) 

The first sub-column can display either: 

* A single green checkmark indicating that the Diary for that transcript has had its Editing Status set to “Completed”  

* A grey pencil indicating that the transcript is in the process of being corrected 

* A single grey checkmark indicating that the transcript has not been corrected 

* A black lock indicating that the transcript has been set to “Locked” and can no longer be edited 

The second sub-column can display: 

* A blue question mark indicating that the transcript has been edited since it was last validated by the [Transcription Checker](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#validating-corrected-transcripts)

* A red X indicating errors or warnings have been found in the transcript by the Transcription Checker 

* A double grey checkmark indicating that the transcript has not been checked by the Transcription Checker 

* A double green checkmark indicating that the transcript has been validated by the Transcription Checker  

## SID

The “SID” column lists the SIDs associated with the audio recordings. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_4.png)

## Transcription

The “Transcription” column provides the [Diary Number](https://github.com/midiaries/datahub/wiki/Glossary#diary-number--diary-) of the base Diary entry and the specific transcript number that has been checked. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_5.png) 

## Validate

The “Validate” column will display either a “Check” or “Recheck” button. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_6.png) 

* The “Check” button appears for transcripts that have not been validated by the Transcription Checker or transcripts that have errors/warnings. Clicking the “Check” button will cause the Transcription Checker to run and either flag any existing errors/warnings or change the transcript status to “Validated” if no errors/warnings are found 

* The “Recheck” button appears for transcripts that have been “Validated” by the Transcription Checker. Clicking the “Recheck” button will cause the Transcription Checker to run again – this is most useful when changes have been made to the transcript or the pronunciation dictionary 
  * If a transcript has been locked, the “Recheck” button will appear grayed out and will not be able to clicked. 

## Status?

The “Status?” column provides more information than the “S” column about the status of the transcript. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_7.png) 

* “Changed” means that the transcript has been edited since the Transcription Checker was last run 

* “Errors: XX, Warnings: XX” means that the Transcription Checker was run, and it found XX number of errors or warnings in the transcript 

* “Needs Validation” means that the Transcription Checker has never been run on the transcript 

* “Validated!” means that the Transcription Checker has been run and found no issues 

## Locking

The “Locking” column can display five possible options: 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_8.png) 

* Nothing, which means that the Diary of that transcript has not had its Editing Status set to Completed and the transcript has not been validated by the Transcription Checker so the transcript is not ready to be locked 

* “Lock”, which means that the transcript has been validated by the Transcription Checker and the Subject’s profile is not missing demographic information 
  * Clicking this button will set the transcript to “Locked” status 
> [!NOTE]
> Clicking the “Lock” button will cause the transcript to disappear from view unless you have checked the “Show Locked” checkbox 

* “Coding”, which means that the transcript has been validated by the Transcription Checker, but the Subject is missing birth year or gender information in the [Coding pane](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-coding) of their Demographic Details 
  * Clicking this button will open the Subject’s Details page so that this information can be added or marked as unknown 

* “Unlock”, which means that the transcript has been “Locked” 
  * Clicking this button will set the transcript to “Unlocked” status 

* “In Use”, which means that a transcript has been “Locked” and a Processing Job is referencing the transcript. 
  * A transcript that is “In Use” cannot be unlocked until the Processing Job that is referencing it is complete. 
  * Processing Jobs are not implemented in the current version of MiDRF, but will be included in a future release.

## Link

The “Link” column contains direct links to the [Diary](https://github.com/midiaries/datahub/wiki/Glossary#diary) page for that transcript. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_9.png) 

## Hide

The “Hide” column allows you to set whether a transcript should be hidden from the Transcriptions tab view. 

> [!NOTE] 
> Checking the “Hide” box will cause the transcript to disappear from view unless you have checked the “Show Hidden” checkbox 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_10.png)  

# Additional Transcription tab features

The “Refresh” button in the bottom lefthand side of the page allows you to refresh the Transcription List without needing to refresh the whole Transcriptions page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_11.png) 

The “Validate Page” button in the bottom lefthand side of the page runs the Transcription Checker on all the transcripts currently displayed in the Transcription List viewer. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/transcriptions_tab_images/UTTT_12.png) 