# What is the MI Diaries Research Framework?  

The MI Diaries Research Framework (or MiDRF for short) consists of two primary components: 

* The MiDRF Admin Portal: a ready-to-use browser-based research tool for storing, viewing, and managing audio and image files, as well as generating, editing, and automatically checking transcripts of the audio recordings.  

* The [MiDRF App Builder](https://builder.mi-diaries.org/): a website that makes it easy to build a configurable mobile app for use on any Android or Apple smartphone to collect data that can be uploaded directly and securely to the MiDRF Admin Portal. 

MiDRF also provides tools for [managing subject demographic information](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab), [maintaining a custom pronunciation dictionary](https://github.com/midiaries/datahub/wiki/Using-the-Dictionary-tab), [generating reports about subjects and collected data](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab), [tracking payment of research participants](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-payment-groups), and more! 
 

## What type of projects can MiDRF be used for?  

MiDRF was primarily developed to provide an easy-to-use mobile app for collecting linguistic data and a browser-based interface for transcribing the collected data, but it can be used for a wide range of other projects. MiDRF has been coded so that it is easy for you to edit and modify the features to fit your needs. 

We hope that this project can be useful for any researcher or educator who would benefit from a mobile data collection app and/or an online data admin portal. We believe these tools can be particularly useful for scholars working with spoken data, such as ethnographers, linguists, and oral historians. 

Projects that have used MiDRF include: 

* [Shtisel Diaries](https://digitalfieldwork.iu.edu/television-lets-talk-about-it/), an ethnographic fieldwork project that collected audio recordings from participants as they watched the TV show Shtisel 

* [Visualizing a Year Like No Other](https://www.youtube.com/watch?v=67XtZwzo_UI), a photovoice project that had MSU Extension 4-H youth members record their thoughts and take photos of their surroundings every week 

* ... and hopefully more to come! If you’ve used MiDRF in your project and would like it to be featured here, please let us know! 
 

## Why would you want to use MiDRF?  

MiDRF comes equipped with useful features, such as: 

* A centralized online database that you can add project team members to as users and control the levels of access that different users have 
  * This also means that team members can use the Admin Portal from any computer and have access to files that are updated in real-time 

* Automatic Speech Recognition processing of uploaded audio files (with working Google Cloud Platform credentials) 

* A browser interface that allows you to listen to audio and edit transcripts on the same page without needing additional software 

* Options to redact specific sections of recordings, which will be removed from the audio and the transcript when they are downloaded 

* Data export options for easy use with other research software, such as Praat, R, Microsoft Excel, etc. 

* A built-in Transcription Checker that will automatically flag transcript errors (such as words that don’t have a pronunciation dictionary entry or segments with overlapping timestamps) before the files are put through a forced aligner 

* The ability to see the progress status of your transcriptions 

* A Content Search bar that allows to search for tokens across multiple transcripts at once using character search strings 

* Subject profiles that store demographic information and categories about participants 

* Seamless integration with mobile apps built using the MiDRF App-Builder so that participant recordings are added directly to your database 

* Open-source code that allows MiDRF to be customizable and maintainable 
 

## What do you need to run MiDRF? 

The minimum resources you will need to get started with MiDRF are: 

* Access to a MySQL 5.7 database with username and password 

* A system with Node, Yarn, and ffmpeg installed for initializing the frontend and backend files 

* The files for the MI Diaries Research Framework [frontend](https://github.com/midiaries/admin-frontend) and [backend](https://github.com/midiaries/admin-backend)  

This will allow you to use MiDRF as a standalone system on a local computer, but you will be unable to utilize the web-dependent functionalities or collect data using the MiDRF Mobile App. 

* To use all the capabilities of MiDRF, you will additionally need: 

* A Docker host for the frontend and backend folders OR a server that can run the Node backend files and somewhere that can deploy the frontend files  

* A web server that can host the MiDRF API and the Admin Portal GUI 

* Access to an SMTP email server 

* Google Cloud Platform (GCP) access for Automated Speech Recognition generated transcripts 

* An Android Application ID and an Apple Application ID 

* The mobile app code from the [MiDRF App-Builder](https://builder.mi-diaries.org/build) 
 

## Who made this and why? 

MiDRF started as a corpus management tool and mobile app built by and for the [MI Diaries Project](https://mi-diaries.org/). After much internal testing and development, grant funding from the [National Science Foundation](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2119975&HistoricalAwards=false) and the [National Endowment for the Humanities](https://apps.neh.gov/publicquery/AwardDetail.aspx?gn=HAA-284835-22) made it possible to redevelop MiDRF as an open-source tool that is easy for researchers to use and modify to fit their needs. 
 

## Reporting bugs and other issues 

If you encounter a bug or some other issue that isn’t addressed in the Wiki pages for MiDRF, check the Issues page of this GitHub repository to see if someone else has reported the issue. If the issue you are having has not been reported, please let us know by submitting a new issue! Using the Issues page of this GitHub repository is the best way to help us see your report and respond to it in a timely fashion. 

You can also use the Issues page to submit requests for features or modifications that you feel would make MiDRF a better tool for researchers, and we will consider implementing it in a future version of MiDRF. However, we cannot promise that we will be able to incorporate every request into future updates. 

You can additionally contact us at [mi.diaries@msu.edu](mailto:mi.diaries@msu.edu) to report issues or ask questions. Please include the phrase “MiDRF Support” along with a short description of your issue or question in the subject line of your email to ensure that it is seen and responded to in a timely fashion.

## Citing MiDRF and its components

MiDRF was designed and implemented by [Betsy Sneller](https://betsysneller.github.io/) and Russ Werner, with support from the National Science Foundation grant [#BCS-2119975](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2119975&HistoricalAwards=false) and the National Endowment for the Humanities Digital Humanities Advancement grant [#HAA-284835-22](https://apps.neh.gov/publicquery/AwardDetail.aspx?gn=HAA-284835-22), with support from the named contributors in the bibliographic entries.

Please cite us if you use MiDRF in research publications.

### Suggested in-text citation for MiDRF components:
* MiDRF App Builder (Sneller et al., 2023) 
* MiDRF Admin Portal (Sneller et al., 2024)
* MiDRF App Builder (Sneller et al., 2023) and Admin Portal (Sneller et al., 2024)

### Bibliographic entries:
* Sneller, Betsy, Russ Werner, Hemkesh Agrawal, Daniel Magaway, Tess Coleman, Shiyu Yan, Albert Crooks. 2023. MiDRF App Builder. [![DOI](https://zenodo.org/badge/702727682.svg)](https://zenodo.org/doi/10.5281/zenodo.13617857)

* Sneller, Betsy, Russ Werner, Jack Rechsteiner, and Connor Bechler. 2024. MiDRF Admin Portal. [![DOI](https://zenodo.org/badge/702727682.svg)](https://zenodo.org/doi/10.5281/zenodo.13617857)


## Contributors 

We would like to thank the following individuals for their contributions to making this project possible: 

* [Jack Rechsteiner](https://jackrechsteiner.github.io/) and [Connor Bechler](https://connorbechler.github.io/) for helping to develop the initial release of MiDRF and writing the accompanying documentation.
