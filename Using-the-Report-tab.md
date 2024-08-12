The reports tab is divided into two sections, Viewable and Downloads. The Viewable section includes links to two tools: the [Summary](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab#summary-diarist-activity) tool and the [Content Search](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab#content-search) tool. [Downloads](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab#downloads) includes a range of download options for the entire corpus of diaries. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/report_tab/report_tab.png)

# Summary: Diarist Activity
The Summary: Diarist Activity page provides an interface for assessing if [Subjects](https://github.com/midiaries/datahub/wiki/Glossary#subject) meet the recording time goal to be paid for a given [Pay Period](https://github.com/midiaries/datahub/wiki/Glossary#pay-period). Pay Periods can be created, edited, and deleted via the [Pay Periods Tab](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-pay-periods). 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/report_tab/report_diary_durations.png)

Select the Pay Period you would like a report for from the dropdown menu underneath the “Report: Diary Duration” page title. You may also generate a report for all periods by selecting “ALL DATES,” the first option listed in the dropdown menu. 

By default, this dropdown menu does not display Pay Periods marked as inactive through the Pay Periods tab. Click the underlined “Switch to all periods” toggle text below the dropdown menu to display both active and inactive Pay Periods. 

When a report is generated, the results are displayed in a display table with seven columns: [Subject ID (SID)](https://github.com/midiaries/datahub/wiki/Glossary#subject-id--sid), [Participant Category](https://github.com/midiaries/datahub/wiki/Glossary#participant-category), the number of [Diaries](https://github.com/midiaries/datahub/wiki/Glossary#diary) the Subject uploaded in the given period, the total number of minutes of audio they’ve recorded, if they qualify for payment given the pay period’s goal duration, if they’ve opted in to payment, and who the payment should be directed to. 

The search bar at the top of the display searches the results by SID. 

The “Qualifies?” column returns a green smiley face icon if the Subject has met the goal duration or a yellow crying face icon if they have fallen short. This is calculated on the basis of if their total recording time for the specified period is equal to or greater than the goal duration for the period.

> [!NOTE]
> If you’ve generated a report for all periods, their total time is still compared against only the goal for one pay period for the result shown in the “Qualifies?” column. 

The “Opt?” column displays a green money icon if the Subject has opted to receive payment, and a red circle with a line through it icon if the Subject has opted out of payment.  

# Content Search

Using the Content Search tool, you can search all diary transcripts for a particular keyword or combination of keywords. All search queries must have at least three characters. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/report_tab/content_search_w_query.png)

By default, Content Search conducts a Boolean search. This means it splits your query by spaces into separate keywords, returning all transcription blocks that contain at least one of the keywords in your query, ignoring their order. Use a plus sign (“+”) before a keyword to require it in all search results, and a minus sign (“-”) before a keyword to exclude any transcription blocks which contain it from the search results. 

Content Search can also be set to search by regular expressions (RegEx). This can be activated by checking the checkbox labeled “RegEx” to the right of the search bar. Regular expression searching allows for searching by specific patterns in the transcript results. Content Search uses mySQL regular expression syntax, which you can read more about in [the official mySQL documentation](https://dev.mysql.com/doc/refman/8.4/en/regexp.html#regexp-syntax).  

> [!NOTE] 
> Make sure to start your query with “.*” if you would like to locate a pattern in the middle of a transcription block, as the period asterisk combination will serve as a wildcard for any preceding context. Otherwise, the search will begin at the front of each transcription block and only match if the block begins with your query. For instance, if you want to search for the word button, the query “.*button” will return all instances of a diarist saying button. The query “button” will only return instances where a diarist begins a transcription block with the word button.  

To only include Transcripts whose [Editing Statuses’](https://github.com/midiaries/datahub/wiki/Glossary#editing-status) have been set to “Completed” (through [Diary Details](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#diary-details)) in your search results, check the checkbox labeled “Comp” to the right of the RegEx checkbox. 

All transcription blocks which match the search query are returned to the Content Search display table, with columns corresponding to the resulting transcription block’s SID, Participant Category, start timestamp, end timestamp, and content. The results can be sorted by any of these columns by clicking any column’s header. On the far right of the table, each transcription block result has a “VIEW” button which will open a new tab with the [Diary Viewer](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-Tab#navigating-recent-diaries) page for the diary the transcription block is in. If a diary has multiple transcripts, results from all of that diary’s transcripts will be returned for the search, not just from the most recent or corrected transcript.

The "DOWNLOAD" button can be used to download an excel (.xls) format file with the resulting transcription blocks organized into nine columns: 
* "SID": the SID of the diary
* "Diary": the Diary # of the diary with the transcription block
* "Duration": the duration of the Diary
* "Status": editing status of Diary set in [Diary details](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#diary-details)
* "Category": the participant category of the Diary
* "Start": starting timestamp of transcription block
* "End": ending timestamp of transcription block
* "Content": text content of transcription block
* "link": a link to the Diary with the transcription block

# Downloads
Seven corpus download options are available from the Downloads section. 
1. Diary List: downloads a CSV with the SIDs and Diary # of each diary in the corpus.    
2. Subject List, w/ demo: downloads a CSV of all Subjects’ SIDs, emails, diary count, diary length, payment group, and both self-provided and coded demographic information, including gender and coded gender, ethnicity and coded ethnicity, current location, location growing up and coded location growing up, coded Parent’s location, age, and birth year. 
3. Transcript Download - Tab: downloads a ZIP containing all transcripts in text format with each transcription block represented by a line containing the speaker number, SID, start timestamp, stop timestamp, and text content of that block, with each element separated by a tab character. 
4. Transcript Download - Tab (Redacted): this is the same as Transcript Download - Tab, but with redacted transcription block’s text content replaced with the text “[REDACTED]”. 
5. Transcript Download - CSV: downloads a ZIP containing all transcripts in CSV format with each transcription block represented by a line containing the speaker number, SID, start timestamp, stop timestamp, and text content of that block, with each element separated by a comma. 
6. Transcript Download – CSV (Redacted): this is the same as Transcript Download - CSV, but with redacted transcription block’s text content replaced with the text “[REDACTED]”. 
7. Transcript Download – Data: this is the same as Transcript Download - Tab, but each transcript text file’s name is assigned based off the upload ID rather than the SID and Diary #.  

