To manually upload a [Diary](https://github.com/midiaries/datahub/wiki/Glossary#diary) through the [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal), navigate to the “Quick Add: Diary” tab in the left-hand sidebar as shown with the arrow in the screenshot below. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_1.png)


# Selecting a Subject

The first step to manually upload an audio file on the “Quick Add: Diary” page, as shown below, is to either select a [Subject](https://github.com/midiaries/datahub/wiki/Glossary#subject) that has a Manual Profile or to add a Manual Profile to an existing Subject. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_2.png) 

> [!NOTE] 
> Subjects with Manual Profiles are simply Subjects that have at least one manually uploaded Diary associated with their profile. Otherwise, there is no difference between Subjects with Participant-created Profiles and Subjects with Manual Profiles.  

To select a Subject with an existing Manual Profile, click the textbox on the left-hard side of the menu pane. To find a specific Subject, you can either type their [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid) into the textbox or scroll through the dropdown menu to locate their SID. Once you have located the Subject for the file you are uploading, click on their SID in the dropdown menu. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_3.png)

To add a Manual Profile to a Subject, click the “Add Profile” button. This will cause a new menu to appear where you can select the Subject you would like to add a Manual Profile to. 

> [!TIP] 
> You can also add a Subject by clicking on the “Maybe add one” text below the “Select from Subjects” textbox. Adding a Subject through this menu follows the same steps that are covered in the [“Adding subjects” section](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-manually) of the [“Using the Subjects tab” wiki page](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab). 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_4.png)

Clicking on the “Select from Subjects” textbox allows you to search for Subjects by their SID, first name, or email. Once you have located the Subject for the file you are uploading, click on their SID in the dropdown menu. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_5.png)

Once you have selected a Subject, you will be able to click on the “Select Subject” button which will add a Manual Profile to the selected Subject. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_6.png) 


# Uploading files

After choosing a Subject with an existing Manual Profile or adding a Manual Profile to a Subject, you will be presented with a menu pane that displays the SID you have chosen, fields to select the date the audio was recorded and the corresponding audio file, and any existing audio files that are associated with the SID. 

> [!NOTE] 
> If you selected the incorrect Subject, you can go back to the top of the page and follow the previous steps to select a different Subject. This will cause the page to repopulate with information about the newly selected Subject. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_7.png)

Clicking the “Diary Date” field will cause a calendar to appear that allows you to select the date that the audio was recorded. Once you have selected the date, click the “OK” button in the bottom right-hand side of the calendar. 

> [!NOTE] 
> The file _must_ have a date associated with it in order to be uploaded. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_8.png)

Clicking on the “Select file(s)” field will allow you to select the audio and/or image files that are associated with the Subject and Date you have chosen. 

> [!NOTE] 
> Any audio file type can be uploaded, but they will be converted to `.wav` and `.mp3` by the backend.

> [!NOTE] 
> If you accidentally select files other than the ones you wish to upload, you can either click the “X” button that appears on the right-hand side of the field to clear the files or click the “Select file(s)” field again to make a new selection that will overwrite the previous selection. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_9.png) 

The “Transcribe?” toggle lets you control whether or not the audio file is passed through an Automatic Speech Recognition service to generate a transcript. If this toggle is set to off, the audio file will not be automatically transcribed by your ASR service. 

After you have selected the Subject, date, and files, clicking the “UPLOAD” button will cause the files to be uploaded to the server. Once the files are finished uploading, the “Existing Diaries” submenu pane will update itself with the newly added Diaries. 

> [!NOTE]
> If the duration of the newly updated Diary is shown as “n/a”, it means that no audio file is detected for the Diary. This can occur if a Diary is uploaded without an audio file or if the backend failed to process the uploaded file properly, indicating either an issue with the installation of the backend or with the uploaded file. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/manually_uploading_audio_images/MUA_10.png) 