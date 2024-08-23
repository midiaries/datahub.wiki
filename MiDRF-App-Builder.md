While the MI Diaries Research Framework (MiDRF) [Admin Portal](https://github.com/midiaries/datahub/wiki/Glossary#admin-portal) enables a research team to collaboratively upload and manage [Subjects](https://github.com/midiaries/datahub/wiki/Glossary#subject) and [Diaries](https://github.com/midiaries/datahub/wiki/Glossary#diary), the MiDRF App is the outward facing component, a mobile application through which research participants can directly contribute audio recordings. 

The app provides a simple interface for registered research participants to record audio, remotely upload audio and photo files to a specified MiDRF backend database, review their previous recordings, and view their progress towards achieving recording goals. These functions are further described below. 

# App Functionality and Layout

## Signing in and managing profiles

Users of the MiDRF App (from here on referred to as Participants) may create and manage multiple profiles on the same mobile device. When a Participant first downloads the app, they will be presented with a blank profile dashboard. In order to start recording Diaries, they will need to create a profile.  

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/app-builder-images/profile_dashboard.png)

To create a profile, they will need to enter their first name, last name, and email. After this, if you have [In-app Sign-up enabled](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#enablingdisabling-default-features), they will be taken to an in-app sign-up form requesting their first name, last name, and email. If In-app Sign-up is disabled, they will be redirected for signup to the [Sign-up URL provided via the Configuration tool](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#managing-app-configuration).  

> [!NOTE]
> If you opt to use an external signup form, the Participant’s profile will be created after the Participant clicks the external signup link, regardless of if they completed the external form correctly.

### Profile versus Subject ID

The creation of a new Participant profile will NOT create a new [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid) in the MiDRF Admin Portal. Instead, it will create a new entry in the [Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab) tab of the portal without an SID. You can then confirm and assign an SID to their profile via the [Edit Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-info) interface.

## Main pages

After creating or signing in to a selected profile, Participants have access to four main pages by default: 
* The Recording page, which allows Participants to record and upload audio with an associated image file (if image uploading is enabled). 
* The Progress Bar page*, which displays how many minutes the profile has recorded during the current pay period. 
* The Statistics page*, which displays the profile’s current goal streak, best goal streak, total contribution in minutes of audio, and longest recording in minutes. 
* The History page, which displays a list of the profile’s previous recordings, allowing the Participant to listen to them, share them, and mark favorites. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/app-builder-images/four_pages.png)

*These pages may be disabled through the [Features](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#enablingdisabling-default-features) section of the App Builder.

### Uploading Diaries

Once their profile is created, the Participant may begin recording via the Recording page, and their recordings will be uploaded automatically to your MiDRF backend server, viewable through the Admin Portal [Diaries tab](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab).  

> [!NOTE]
> When a Participant first begins uploading diaries, you must use the [Add SID](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#adding-sids-to-new-diaries) interface of the Admin Portal to link their diaries with an SID. This process does not occur automatically, even if an SID has already been assigned to the Participant’s profile via the [Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-Tab) interface of the Admin Portal. 

# Using the MiDRF App Builder

The MiDRF App Builder provides an interface for researchers to customize and build a copy of the MiDRF App for deployment on iOS and Android devices with minimal programming. 

However, as with the backend, successful deployment of a MiDRF app will most likely require the assistance of an IT professional familiar with deploying mobile apps, a signup form, and a fully set-up MiDRF backend server (see [Setting up MiDRF](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework) for more details on this process).  

## Navigating the App Builder

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/app-builder-images/full_app-builder.png)

The App Builder interface is split into three major vertical sections. On the left side of the screen, a navigation panel is provided, with the following links:  
* “Home”: an outside link that redirects to the MiDRF App Builder homepage  
* “About”: an internal link that opens a popup with the project credits 
* “MI Diaries”: an outside link that opens the MI Diaries project homepage 
* “Color Selector” -> “Identifiers”: internal links to the various App Builder tools described below 
* “Save”: an internal link that downloads the current App Builder project for future reloading 
* “Continue”: an internal link for uploading previously saved App Builder projects 
* “Build App”: checks if all required fields are filled, and if so, builds and downloads a deployment-ready MiDRF App 

The center vertical section of the App Builder interface is composed of the App Builder tools described below, and you can navigate between them using the scroll bar on the right or the navigation bar described above. 

The rightmost panel of the screen displays an interactive demo of the customized MiDRF App, displaying any visual changes you’ve made using the tools below. You can interact with the demo by clicking on the screen, which provides demo versions of each of the [four major app pages described above](https://github.com/midiaries/datahub/wiki/MiDRF-App-Builder#Main-Pages). Otherwise, you can click on the arrows below the screen to move through the pages sequentially, moving from Profile Selection -> Dashboard -> Recording -> Progress Bar -> Statistics -> History, and then repeating. 

## Using the color selector

The Color Selector tool is used to set the application color theme, and itself is split into three major settings: Main Colors, Text Colors, and Additional Colors. There is also a section for Additional Settings. 

### Main colors

The primary color selector controls the app background and fill-in colors for button icons, the secondary color selector controls the background colors of the button boxes, and the tertiary color selector governs the cutout background color. 

The “Link to Primary Color” toggle switch controls if the secondary and tertiary colors are generated by default from the primary color, with the secondary color being set to a slightly lighter shade of the primary color and the tertiary color being set to a significantly lighter shade of the primary color. 

### Text colors

The primary text color selector controls the color of the text below the logo at the top, the text underneath the Progress Bar, and the back arrow and navigation panel icons in the upper left and right corners, respectively.  

The secondary text color selector controls the label text inside the Progress Bar, Statistics Buttons, and History diary list.  

The statistics text color selector controls the color of numbers on the Progress Bar and Statistics pages. 

### Additional colors 

The filled progress bar color selector controls the filled section of the progress bar, while the unfilled progress bar color selector controls the unfilled section. 

The favorite button color selector controls what color the favorite button icon on the history page turns when it is clicked. 

### Additional settings 

This subsection includes the “Reset Colors” button, which resets the app’s colors to the default color palette. 

## Uploading images for logos and icons 

The Image Upload tool can be used to upload images for several components of the app. Only images in .png and .jpg format can be uploaded. 
* “Brand Logo”: The logo displayed at the top of the app. Should be high resolution. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/app-builder-images/brand_logo.png)

* “University Logo”: The logo displayed on the bottom of the application. Should be high resolution. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/app-builder-images/university_logo.png)

* “Application Icon”: The mobile home screen icon. After one is uploaded, an onscreen cropping tool will pop up, as the image should be square to work optimally. 
* “Background Image”: If uploaded, this image is displayed instead of the primary application color for the app background. 

## Selecting a font 

The Font Selector tool is used to select the app’s font. One of seven default fonts can be selected (Arial, Times, Courier, Lato, Open Sans, Roboto Slab, or Roboto), or a new font can be uploaded as a .ttf file. 

## Enabling/Disabling default features

The Features tool can be used to disable four features enabled by default.  

Two of these are options described in the [Main Pages](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#main-pages) section above: the Progress Bar page and the Statistics page, which are primarily useful if you are using MiDRF [Pay Periods](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-pay-periods) and recording goals to incentivize Diary submissions. 

Disable Photo Upload if you do not want Participants to be able to submit pictures along with their diary entries. 

Disable In-app Sign-up if you’d like to manage participant signups through an external form. If you disable In-app Sign-up, an additional option for adding a Sign-up URL will be added to the [Configuration tool](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#managing-app-configuration). 

## Managing app configuration 

The Configuration tool has two labeled text entry forms visible by default. If you have already launched your backend server, both of these values should be available in the [.env file of the backend server](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#backend). 

* “Base API URL”: the URL of your MiDRF backend server 
   * Ex. “https://yourservername.edu” 
* “Form Secret”: a code for granting the diary app access to the backend server, which can be generated during app creation using the “Generate” button. 

If you have disabled In-app Sign-up using the [Features tool](https://github.com/midiaries/datahub/wiki/MiDRF-App%E2%80%90Builder#enablingdisabling-default-features), a third labeled text field, “Sign-up URL”, will become visible. Insert the URL of your external sign-up form here. 

## Setting app identifiers 
The Identifiers tool includes three labeled text entry forms. The first two should be set by whoever is responsible for deploying the mobile app. 
* “Android Application ID”: The application ID used to identify and distribute the specific MiDRF App instance on Android devices and the Google play store. 
* “Apple Application ID”: The application ID used to identify and distribute the specific MiDRF App instance on Apple devices and the Apple store. 
* “Application Name”: The application name displayed after deployment. 

## Generating your app code 
Once you have finished the steps above, click the Build App button at the bottom of the lefthand menu. This will generate a downloadable .zip file with the code for your MiDRF App according to the settings you specified in the previous steps.  