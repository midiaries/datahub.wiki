# Navigating recent diaries
Clicking on the Diaries tab displays the Recent Diaries viewer, which allows you to sort and search through all uploaded diaries. The interface of the viewer includes a [search bar](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#searching-recent-diaries), a [toggle switch for showing hidden diaries](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#showing-hidden-diaries), the main display of diaries with various [metadata columns](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#using-the-diary-display-columns), and navigation and display buttons on the bottom. To [view a specific diary](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#viewing-diaries), click the “VIEW” button on that diary’s row of the display table. 

![MI Diaries web app interface](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/diaries_viewer.png)

## Searching recent diaries 
The search box in the diary viewer can be used to search through all diaries in the database. You may search by [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid), date uploaded (in yyyy-mm-dd format, as in the “Diary #” column described below), and [Participant Category](https://github.com/midiaries/datahub/wiki/Glossary#participant-category). Searches must only include one of these types of queries; searches containing multiple (for example, both a SID and a date) will return no results. 
## Showing hidden diaries 
The toggle switch to the right of the search bar controls if hidden diaries are displayed in the viewer. By default, the switch is set to hide hidden diaries, as indicated by the struck through eye icon to the left of the switch. Clicking the switch will show hidden diaries and add an additional column to the diary display with each diary’s visibility setting. Diaries may be set to hidden through the Diary Viewer. 
## Using the Diary display columns 
By default, diaries are displayed in their upload order, not by date. You can sort the diaries by column by clicking on a column header. Clicking once will sort the diaries by the value of that column in ascending order, from smallest to largest, clicking twice will sort by descending order from largest to smallest, and clicking three times will stop sorting by the value of that column. There are seven default columns in the Recent Diaries viewer: 
* “S”: displays two icons indicating [Editing Status](https://github.com/midiaries/datahub/wiki/Glossary#editing-status). The left icon shows a pencil if the diary editing status is set to “In Progress” and a green check mark if the status is set to “Completed.” The right icon displays a red X if there are errors in the transcript (described further in the [Correcting Diaries](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#correcting-diary-transcripts) section below), or two green check marks if the transcript has no errors. 
* “SID”: displays the Subject ID for the participant who uploaded the diary.  
* “PUB”: displays “Y” if the participant has granted permission for the publication of the diary or “N” if the participant has not granted permission. 
* “Feat”: displays a smiley face with stars for eyes if the diary has been selected to feature in the [Diary Viewer](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#navigating-recent-diaries) described below.  
* “Group”: displays the Participant Category of the diary’s Subject.  
* “Diary #”: displays the diary’s [Diary Number](https://github.com/midiaries/datahub/wiki/Glossary#diary-number--diary-), which is composed of the date the diary was uploaded as well as the diary’s number out of the total number of diaries that participant uploaded on the date listed. This column will also display a landscape icon to the left of the Diary Number if the Diary includes image files. 
* “Duration”: displays the length of the diary’s audio file. If this shows “n/a”, it means that no audio file is detected for the Diary. This can occur if a Diary is uploaded without an audio file or if the backend failed to process the uploaded file properly, indicating either an issue with the installation of the backend or with the uploaded file. 
## Adding SIDs to New Diaries 
If you have deployed an instance of the [MiDRF App](), when a new Participant uploads a diary via the app, it will appear in the [Recent Diaries Viewer](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#navigating-recent-diaries) display table with an “ADD SID” button in place of a Subject ID (SID), and “(no SID)” in its [Diary Details](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#diary-details). 

To link all diaries from that Participant with an existing SID, click the “ADD SID” button in the Recent Diaries Viewer or the “EDIT PROFILE” button in Diary Details. This will also make it so that all future Diary submissions from that Participant are associated with the chosen SID. 

This will open a window labeled “EDIT DETAILS” or “EDIT PROFILE” that allows you to select an SID for the diary from a dropdown menu of all confirmed SIDs. This window displays the first name and the email address of the Participant who uploaded the diary, as well as a searchable dropdown menu labeled “Select from Subjects”. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/profile_edit_screen.png)

If an SID has already been generated and confirmed for the Participant through the [Subjects Tab](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab), it should pop up in the search box when you type in the Participant’s email. If there is no confirmed SID with the same email as the Participant who uploaded the dairy, click the “Maybe add one” text below the search bar to open the [Add a Subject](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-manually) interface without leaving the current page. Changing the profile will update the diary’s Share Permission but will not change its Diary Number. 
# Viewing Diaries 
The Diary Viewer interface is divided into four major sections: Diary Details, Audio, Transcripts, and Attachments. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/diary_viewer.png)
![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/diary_attachments_section.png)

## Diary Details 
The first section of the viewer displays the major information associated with the diary entry, including SID, Share Permission, “Entry” (the date, diary number, and if the diary was uploaded manually or from the mobile app), the time of submission, and the duration of the recording. 

If there is no SID assigned to the profile or you’d like to change which profile and SID is associated with the diary entry, click “EDIT PROFILE.” This will open the [Add SID](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-manually) interface described above. 

There are also two toggle switches on the right side of the Diary Details section: “Hidden?”, which toggles if the diary is hidden in the [Recent Diaries] viewer, and “Feature Diary?”, which controls if the diary is shown as featured in the “Feat” column of the [Recent Diaries](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#navigating-recent-diaries) viewer. 

Under the two toggle switches, there is a red "DELETE DIARY" button. Clicking this button will open a popup window that displays the number of files, transcripts, and sentences that will be deleted with the diary entry. Click the "WHOOPS" button at the bottom to cancel deletion, or the "YES" button to confirm it.

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/delete_diary_window.png)

At the bottom, there is an “Editing Status?” drop-down menu, which allows you to set the current editing status of the diary’s transcript to “Not Started,” “In Progress,” or “Completed.” This status is displayed in the first column of the [Recent Diaries](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#using-the-diary-display-columns) display table. 
## Audio 
The Audio section displays an audio player for listening to the diary’s audio, as well as a “Download audio as...” drop-down menu with a “DOWNLOAD” button next to it. 

The audio player allows you to play or pause the diary’s audio, as well as adjust the volume and playback speed (by clicking the three dots on the far-right side). 

The “Download audio as...” drop-down menu allows you to select the download format. You can choose to download the original audio file, a WAV version, an MP3 version, or an MP3 version with the transcription blocks that are set to be redacted in the transcript (a process described below in the [Correcting Diary Transcripts](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#correcting-diary-transcripts) section) set to silent. Click the “DOWNLOAD” button to download the audio in the selected format.
 
## Transcripts 
The Transcripts section will display any transcripts which have been uploaded manually or generated by Google Cloud Platforms’ (GCP) automatic speech recognition tool and also includes an interface for correcting these transcripts which is described below in the [Correcting Diary Transcripts](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#correcting-diary-transcripts). 

When a diary is first uploaded from the mobile app (or uploaded manually with the “Transcribe?” toggle switch toggled), the backend will attempt to send the diary’s audio file to GCP for automatic transcription, and the Transcripts section will display the number of times this process has been attempted/performed, as well as a short message stating the recording is being processed. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/transcript_processing.png)

If your GCP credentials are invalid, this process will never complete, and an error message will be generated at the backend. When the process does complete, the status text will update to “Processed”. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/transcript_processed.png)

You may also click the “IMPORT A TRANSCRIPT” button in the upper right-hand corner of the Transcripts section to upload a previously created transcript. Transcript files must be in .txt format and follow a very particular format. Their first line must contain four or five column headers separated by a tab character: “Speaker” (for speaker number), optionally “Header2” (for SID number), “Chunk_Start”, “Chunk_End”, and  “Chunk” (for the transcript text). Each subsequent line of the transcript should correspond to a chunk of audio and include the speaker number as a digit, SID number as a string if you include the Header2 column, the start time of the chunk in seconds (precise up to a hundredth of a second), the end time of the chunk in seconds (precise up to the hundredth of a second), and finally the text as a string. This is notably the same kind of transcript generated by the system if you select the "Timestamps" option from the transcript download menu described below. Each of these pieces of information should also be separated by a tab character. A successfully uploaded transcript’s status text will display “Imported from file”.

| Speaker | Header2 | Chunk_Start | Chunk_End | Chunk |
|---------|---------|-------------|-----------|-------|
| 1 | MDF-00001 | 0.91 | 4.50 | When I was around maybe 10 years old |
| 1 | MDF-00001 | 7.01 | 9.40 | I was out in the backyard |

If you did not originally generate a transcript through GCP or would like to regenerate a new transcript, you can click the “REGENERATE” button in the upper right corner of the section, which will resend the audio to GCP for transcription. 

Upon the successful automatic transcription or processing of an uploaded transcript, the transcript viewer/editor (described in the [Correcting Diary Transcripts](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#correcting-diary-transcripts) section below) and downloader will become available for that transcript. 

The “Download Transcript as...” drop-down menu allows you to select a download format for downloading transcripts. You can choose to download a timestamped transcript in text format, a non-timestamped transcript in text format, a timestamped transcript in CSV format, or a ZIP file containing the audio as a .wav file, the transcript as a .textgrid file, and the speaker demographics as a .speaker file. Each of these formats also offers a redacted version, with the transcription blocks that are set to be redacted in the transcript (a process described below in the [Correcting Diary Transcripts section](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#flagging-blocks-to-be-redacted) set to “[REDACTED]”. Click the “DOWNLOAD” button to download the audio in the selected format.  

Timestamped transcripts, either text or CSV, have the same basic format, displaying the SID, start timestamp, end timestamp, and text content for each transcription block. 

## Attachments 

If image files are uploaded with a Diary, they will be displayed in this section. 

# Correcting Diary transcripts
If your GCP credentials are valid or a transcript is uploaded with the diary manually, the transcript viewing and editing interface will become available. To view this interface, which is hidden by default, you must click the downward facing arrow to the right of the transcript download menu of the transcript you’d like to edit.  

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/diary_transcript_viewer.png)

> [!NOTE]
> The red “DELETE THIS TRANSCRIPT” button at the very top of the transcript interface will irreversibly delete the transcript. 

## Transcription block layout 
Each “section” of a transcript is called a transcription block. Each block has (in order):  
* A “Play Audio” button. 
* A timestamp marking the beginning of that block. 
* A timestamp marking the ending of that block. 
* A speaker number indicating who is speaking in that block. 
* A flag button to mark if the block contains information that needs to be redacted. 
* The actual written transcript of that block. 
* A plus button to add a new transcription block after the current block. 
* A trash button to delete that transcription block. 

## Modifying block timestamps 
Timestamps are displayed in seconds, with GCS generated transcripts being precise to the tenth of a second. 

The timestamps for transcription blocks must never overlap. The image below shows an example of timestamps that will create an error, as the end time of the first block is later than the start time of the next block. This error will be noted when the transcript is checked. 

Note: Transcription blocks can have overlapping timestamps if the blocks are associated with different speakers. The Spk# column can be used to change the speaker number for a given transcription block. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/bad_timestamps.png)

However, a block can have a start time identical to the previous blocks’ end time, as shown in the image below, as the backend will automatically add 1ms to the start time of the second block when the transcript is downloaded.

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/good_timestamps.png)

To ensure proper functionality of the transcript features of MiDRF, we recommend using transcription blocks that are no shorter than 60 milliseconds and no longer than 75 seconds. 

## Adding and deleting blocks
The green plus button at the end of the block will add a new block immediately after that block. It’s important to note that the new block does not have an ending time, so you should add the appropriate time as soon as possible.

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/no_stopping_time.png)

To delete a block, simply click the red trash button.

## Flagging blocks to be redacted

For many research projects, data won’t need to be redacted. This capability was added to MI Diaries to enable us to share anonymized audio and transcripts with external partners (the Library of Michigan), from participants who opted-in to having their data shared. For data processing of any entries with redacted components, researchers can opt to analyze the full version or the redacted version.  

Click on the flag button if you want to redact a block. Blocks that are flagged are replaced with silence in audio files when you choose to [download one as a “Redacted MP3”](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#audio) and replaced with “[REDACTED]” in transcript files when you choose to download one of the [redacted transcript download options](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#transcripts).  

## Validating corrected transcripts 

Clicking the “CHECK” button at the top of the current transcript’s entry—located on the far-right side of the transcript number—will perform an automated validation of your transcript. 

A status indicator is located to the left of the “CHECK” button. Before the transcript has been validated, it is orange and reads “Needs Validation.” Once the “CHECK” button has been clicked, if there are no further errors, it will turn green and read “Validated.” If changes are made to the transcript after it has been validated, the status indicator will turn pale blue and read “Changed”. If there are any errors or warnings, the indicator will turn red and specify the number of each. 

This validation will return errors if there are words in the transcript that are not included in the Dictionary, if there are overlapping or otherwise incorrect timestamps, or if there are any other formatting issues. It will also return warnings for possible mistakes, like empty blocks. Notably, however, validation will not correct inaccuracies in the transcription. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/diaries_tab_images/errors_and_warnings.png)

Errors are displayed with start time stamps that are interactive links which will take you to the offending block in the transcript, as well as the type of error/warning, the offending component of the block, and a description of the actions needed to resolve the error/warning. 

If the error is due to a word not being in the dictionary and you’d like the word to be added, click the underlined “Add to Dictionary” text in the action(s) description to open the dialogue box to [add the word to the dictionary](https://github.com/midiaries/datahub/wiki/Using-the-Dictionary-tab#adding-editing-and-deleting-words) without leaving the page. You can learn more about the Dictionary capabilities of the MI Diaries Framework on [Using the Dictionary tab](https://github.com/midiaries/datahub/wiki/Using-the-Dictionary-tab).