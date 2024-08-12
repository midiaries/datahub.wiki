You can navigate to the Subjects tab from the [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) by clicking on the section titled “Subjects” in the left-hand sidebar, as indicated in the photo below by the arrow. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_1.png)


# Adding Subjects manually 

To begin adding a [Subject](https://github.com/midiaries/datahub/wiki/Glossary#subject) in the Subjects tab, click on the “Add Subject” button found at the bottom of the page. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_2.png) 

This will open the “Add a Subject” menu which has four separate pages listed at the top: “Info”, “Bio/Demo”, “Coding”, and “Comments”. Each of these pages will be covered individually in the sections below. 

> [!NOTE] 
> A Subject profile needs either [a Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid) or a first name, last name, and email to be saved. 


## Adding Subjects: Info 

The first page displayed in the “Add a Subject” menu is the “Info” page, which contains the information that affects how the Subject is identified throughout the Admin Portal. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_3.png) 

The “Hide Subject?” toggle button in the top right controls whether the Subject is hidden on the main Subjects page. If this button is toggled to be on, then the Subject will only appear on the main Subjects page and in Subject searches if the search bar is toggled to show hidden subjects. 

> [!NOTE] 
> Hiding a Subject only affects the results of the Subjects tab. The audio files associated with the Subject will still appear elsewhere. [Audio files can be hidden using the Diaries tab](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab).  

The “Subject ID” text field is used to assign a unique identifier to the Subject’s profile. The text field will allow any combination of numbers, letters, and symbols, but it will not allow you to assign a Subject a SID that is already associated with another profile. If the SID is already associated with another profile, a warning will appear below the text field and you will not be able to save the profile. 

Clicking the text “Click to save and assign next SID” underneath the “Subject ID” text field will generate the next available SID based on the settings you specified in the [backend `.env` configuration file](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#backend); e.g. TEST-001. 

The “Confirmation Status?” field is a dropdown menu that allows you to select if a Subject should be labelled as “Confirmed”, “Ignore/Discard”, or “Duplicate”. Leaving this field blank causes the Subject to appear as having no status. These options change the symbol displayed for that Subject in the Status column of the Subject search page. 

> [!NOTE] 
> Setting a Subject’s “Participant Category” is required if their status is set to “Confirmed”. 

The “First Name”, “Last Name”, and “Email” text fields allow basic information about the Subject to be entered. 

The “Participant Category” dropdown menu allows Subjects to be assigned to one or more of the [Participant Categories page](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-participant-categories) of the [Manage tabs](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs). MiDRF comes with 5 default Participant Categories: Adult, Teen, Kid, Team, and Test. 

The “Consented?” toggle can be used to track whether consent has been obtained from the Subject to use their data for research purposes. 

The “Opted Out of Payment?” toggle can be used to track whether the Subject indicated they do not wish to be compensated for their participation.  

The “Payment To” dropdown menu allows the selection of where the Subject’s participation payment should be sent. By default, the only option is “Me (Self)” which indicates that payment should be sent to the Subject. Additional payment options can be created in the [Payment Groups page](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-pay-periods) of the [Manage tabs](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs). 

Once you are finished adding the information that you would like to, you can press the “Save” button in the bottom right to save your changes and close the “Add a Subject” window or you can navigate to one of the other pages of the “Add a Subject” window to continue adding information. 
 

## Adding Subjects: Bio/Demo 

If you are using the MiDRF Admin Portal along with the [MiDRF App-Builder](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder) or the [browser-based MiDRF sign-up form](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#configuring-the-online-sign-up-form), then the Bio/Demo pane of the “Add a Subject” window is the location that stores the information provided by the participant during sign-up. 

The information in the Bio/Demo pane can also be edited or added manually. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_4.png) 

Clicking the “Date of Birth” field will cause calendar windows to appear that allow you to select the year, month, and date for the Subject's date of birth. 

The “Gender” and “Ethnicity” text fields allow the corresponding demographic information about the Subject to be entered. 

The “Education” dropdown menu allows you to select multiple options from the categories of “Elementary”, “High school”, “Some college”, “Bachelor’s degree”, “Master’s degree”, and “Professional degree or PhD” for the Subject. 

The “How did you hear about us?” and “Anything else you’d like to tell us?” text fields allow for relevant open-ended information to be added regarding the Subject. 
 

## Adding Subjects: Coding 

The Coding pane of the “Add a Subject” window stores information about the Subject that is manually coded by the researcher and is used for [report generation](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab) and [MFA TextGrid downloads](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#transcripts). 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_5.png) 

The “Birth Year” text field allows you to enter the year of birth for the Subject.  

> [!NOTE] 
> If "Date of Birth" information is provided in the Bio/Demo pane, then the text below this field will display “Subj Entered:” followed by the date of birth information; otherwise, the text below this field will display “Subj Entered: undefined”. 

The “Gender” dropdown menu allows the selection of the Subject’s gender from the options “M” (male), “F” (female), or “X” (other). 

> [!NOTE] 
> If “Gender” information is provided in the Bio/Demo pane, then the text below this field will display “Subj Entered:” followed by the gender information; otherwise, the text below this field will display “Subj Entered: undefined”. 

The “Ethnicity (select multiple)” dropdown menu allows the selection of multiple options for the Subject’s ethnicity from the U.S. Census categories of “Asian/Pacific Islander”, “Black or African American”, “Hispanic or Latino”, “Native American or American Indian”, “White or Caucasian”, and “Other”. 

The “Ethnicity (notes)” text field allows for additional information about the Subject’s ethnicity to be recorded. 

The “Occupation”, “Residential History”, and “Other notes” text boxes allow for additional information to be added to the Subject’s profile. 
 

## Adding Subjects: Comments 

The Comments pane of the “Add a Subject” window provides a fully functional text editor with HTML support for recording any Subject information that is not captured in the fields of the other “Edit Subject” panes. 

> [!NOTE] 
> These comments are only visible in the Comments pane of the “Add a Subject” or “Edit Subject” window. They do not appear in Subject Details pages or generated reports. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_6.png)


# Editing Subject information 

The information for a Subject can be edited from the Subjects page by clicking the grey pencil icon in the right-hand column for that Subject. This opens the “Edit Subject” window, which functions identically to the “Add a Subject” window. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_7.png)  
 

# Searching Subjects 

The Search bar at the top of the main page of the Subjects tab allows you to find specific Subject entries based on their SID, first name, email, Subject status, or Participant Category. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_8.png)  

To view Subjects that have been hidden, the “Show Hidden” toggle in the top right of the page must be set to “On”. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_9.png) 

When “Show Hidden” is turned on, hidden Subjects are displayed with an additional crossed out eye icon to indicate that they have the “Hide Subject?” attribute enabled. 
 

# Managing Subject profiles 

If you would like to edit the information of a Subject that has already been created, clicking the pencil icon will bring up the “Edit Subject” window. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_10.png)  
 
The information that can be edited for an existing Subject is the same as the information for [Adding a Subject](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-info). 

To delete a Subject from your database, press the red trashcan icon. This will cause a menu to appear that asks you to confirm that you would like to delete the entry for that Subject.  

> [!NOTE] 
> Deleting the entry for a subject DOES NOT reset the SID count for the project. An SID used for a deleted subject will not be reusable for future subjects. This is to prevent confusion about Diary/SID association. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_11.png)   

# Viewing Subject details 

The “Subject Details” page can be opened for a Subject by clicking the “View” button. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_12.png)   

The “Subject Details” page displays the information that is stored in that Subject’s profile. Additionally, users with roles that allow editing can click the “Edit Details” button in the top right to bring up the [“Edit Subject” window](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#editing-subject-information). 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/subjects_tab_images/UTST_13.png)   
 

# Updating Subject profiles that are generated by mobile or browser sign-ups 

If you are using the MiDRF Admin Portal along with the [MiDRF App-Builder](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder) or the [browser-based MiDRF sign-up form](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#configuring-the-online-sign-up-form), then a Subject profile will be created for the participant in your Admin Portal after they complete the sign-up form.  

Information from the sign-up form will be used to fill in parts of the Info pane and Bio/Demo pane of the Subject profile; however, some fields will need to be manually updated. 

The Info pane will already have data for the “First Name”, “Last Name”, “Email”, and “Consented?” fields based on the information provided by the participant on the sign-up form. 

The “Subject ID”, “Confirmation Status?”, “Participant Category”, and “Payment To” fields will need to be updated manually. You can read more about these fields in the [Adding Subjects: Info documentation](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-info). 

The Bio/Demo pane will include all the demographic information provided by the participant on the sign-up form. We recommend using the Coding pane to update information about the Subject, instead of directly editing the participant provided answers in the Bio/Demo pane. 

 