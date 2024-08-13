This tutorial will cover the steps necessary to go from initially logging into the MiDRF [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) to downloading transcripts and reports for your data. 

This tutorial assumes that you already have at least one participant with at least one recording that you will be manually uploading. If you are interested in collecting data remotely with your own version of the MiDRF mobile app, you can learn more about how to set that up on the help page for [the MiDRF App-Builder](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder). 

Once you have deployed the [frontend](https://github.com/midiaries/admin-backend) and [backend](https://github.com/midiaries/admin-backend) servers and navigated to the login page of the Admin Portal, you will need to provide a username and password to access your version of MiDRF. The default login credentials are: 

* Email Address: `setup@this.app`  

* Password: `ChangeMePlease!` 

> [!TIP]
> You can learn more about adding users and resetting passwords for user accounts [here](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-users).  


# Adding a [Subject](https://github.com/midiaries/datahub/wiki/Glossary#subject)

After logging in, click on the Subjects tab in the lefthand sidebar to bring up the Subjects page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_1.png)

At the button of the Subjects page, click on the “Add Subject” button. This will bring up the “Add a Subject” sub-window. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_2.png)

Clicking the text “Click to save and assign next SID” underneath the “Subject ID” text field will generate a [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid) based on the settings you specified in [the backend `.env` configuration file](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#backend); e.g. TEST-001. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_3.png)

Click the “Save” button in the bottom right of the sub-window to create the new Subject profile and close the sub-window. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_4.png)

> [!TIP]
> You can learn more about the features of the Subject Information sub-window and the available demographics fields on the [Using the Subjects tab page](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab). 


# Uploading a Diary

Click on the Quick Add: Diary tab in the lefthand sidebar to bring up the Manually Add Diary page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_5.png)

Click the “Add Profile” button to cause the “New Profile” pane to appear. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_6.png)

Select the SID you created from the “Select from Subjects” dropdown menu. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_7.png)

Click the “Select Subject” in the bottom right of the “New Profile” pane. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_8.png)

Click the “Diary Date” field in the “Add Diary” pane and select the recording date of the audio that you are uploading and press the “OK” button. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_9.png)

Click the “Select file(s)” field in the “Add Diary” pane and select the audio recording file that you wish to upload. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_10.png)

For the purposes of this tutorial, leave the “Transcribe?” toggle toggled on (its default setting) so that the audio diary will be passed to Google Cloud Platform for automatic speech recognition (ASR) transcription. 

Click the “Upload” button and wait for the file to upload to the database. 

> [!TIP]
> You can learn more about manually uploading diaries on the [Uploading Diaries manually page](https://github.com/midiaries/datahub/wiki/Uploading-Diaries-manually). 


# Viewing and correcting your uploaded Diary

Click on the Diaries tab in the lefthand sidebar to bring up the Recent Diaries page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_11.png)

Click the “View” button in the rightmost column of the SID with the audio file that you uploaded to bring up the Diary Details page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_12.png)

Navigate to the “Transcripts” pane and click on the arrow on the righthand side to expand the pane to view the transcript. 

> [!NOTE] 
> If the audio recording is more than 5 minutes long, it may take some time before the ASR returns a completed transcript. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_13.png)

Check the transcript for errors and make any changes or redactions that are necessary.  

> [!TIP]
> You can learn more about correcting diary transcripts in the [Correcting Diary Transcripts section](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#correcting-diary-transcripts). 

Click the “Check” button in the top right corner of the Transcripts pane to validate the transcript with the Transcription Checker. If errors are found, fix them and click the “Check” button again (repeat until no errors are found). 

> [!TIP]
> You can learn more about validating transcripts and using the Diary Details page on the [Using the Diaries tab page](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab). 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_14.png)

If the transcript has words that are not in the MiDRF base dictionary, this will produce a word error. Resolve this error by clicking the underlined “Add to Dictionary” text in the error menu and adding the word to the dictionary. If you want to use the resulting transcription with FAVE-Extract, provide the word’s pronunciation using the [ARPAbet phoneme set](http://www.speech.cs.cmu.edu/cgi-bin/cmudict#phones).  

> [!TIP]
> You can learn more about the pronunciation dictionary and adding words to it on the [Using the Dictionary tab page](https://github.com/midiaries/datahub/wiki/Using-the-Dictionary-tab). 


# Downloading your processed files

Click the “Download Transcript 1 as...” dropdown menu and select your desired file type.  

> [!NOTE] 
> As of the time that this documentation was written, [FAVE-Extract](https://github.com/JoFrhwld/FAVE) requires age and gender for normalization, so the Subject needs to have their birth year and gender in the Coding pane of their Subject Profile if you wish to use the “MFA TextGrid (ZIP, tg + wav)” download options with FAVE-Extract. 
 
![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_15.png)


# Generating reports

Click on the Reports tab in the lefthand sidebar to bring up the Reports page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_16.png)

The Reports page provides another location to download Diary transcripts. There are other data outputs that can be found on this page, such as downloads for Subject demographic information or a search function to find specific content in transcripts. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/tutorial_images/Tutorial_17.png)

> [!TIP]
> You can learn more about using the Reports page on the [Using the Report tab page](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab). 