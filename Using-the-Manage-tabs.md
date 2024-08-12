Unlike the other tabs described elsewhere in the MiDRF documentation, the “Manage” sidebar button is not its own tab, but instead is a container for four other tabs: [Participant Categories](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-participant-categories), [Payment Groups](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-payment-groups), [Pay Periods](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-pay-periods), and [Users](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#managing-users). 

# Managing Participant Categories 

The Participant Categories tab is used to create and manage [Participant Categories](https://github.com/midiaries/datahub/wiki/Glossary#participant-category): the major categories used to sort [Subjects](https://github.com/midiaries/datahub/wiki/Glossary#subject) for analysis or study.  

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/participant_category_tab/participant_category_viewer.png)

The Participant Category viewer features a display table with four columns: 
* “Name”: a full name for the Participant Category that is displayed in the Participant Category display and the [Edit Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#editing-subject-information) interface. 
* “Short”: an abbreviated name for the participant category is displayed in all of the table displays ([Recent Diaries](https://github.com/midiaries/datahub/wiki/Using-the-Diaries-tab#navigating-recent-diaries), [Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab), [Content Finder](https://github.com/midiaries/datahub/wiki/Using-the-Report-Tab#content-search)). 
* “Enabled?” :  this column includes a checkbox which indicates if this group is assignable to new Subjects and visible on the Participant Category display table. If the box is unchecked, the Participant Category will no longer be assignable to new Subjects, although any Subject previously assigned that category will not be changed. 
* The fourth column has no header, but includes two icons, a green pencil and red trash can. Click on the green pencil to [edit a Participant Category](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#editing-or-adding-participant-categories), and the red trash can to delete the Participant Category. 

The search bar at the top of the display searches both the “Name” and “Short” columns.  

The toggle switch to the right of the search bar controls if inactive Participant Categories are shown on the display table: if the switch is set to the right, inactive categories are shown, whereas if the switch is set to the left, inactive categories are hidden. The eye icon to the left of the switch indicates this as well, as it is struck through if inactive categories are hidden. 

At the bottom of the display table, there is an [ADD PARTICIPANT CATEGORY](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#editing-or-adding-participant-categories) button. 

The MiDRF Admin Portal comes enabled with 5 default Participant Categories: Kid, Teen, Adult, Team (Internal), and Test Data (Ignore). 

## Editing or adding Participant Categories 

When you click the pencil icon on the Participant Categories display table or click the “ADD PARTICIPANT CATEGORY” button at the bottom of the display table, a small popup window with three interactable items will open: 
* A text entry field labeled “Short/Menu Name” for inputting the abbreviated name of the category for display in the display tables and menus mentioned above. 
* A toggle switch labeled “Enabled” or “Disabled,” corresponding to “Enabled?” on the display table. 
* A text entry field labeled “Group name” for inputting the full category name. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/participant_category_tab/participant_category_edit.png)

Click the “SAVE” button at the bottom to save any changes or confirm the addition of a new category, or the “CANCEL” button to discard any changes.

# Managing Payment Groups 

The Payment Group tab is used to create and manage [Payment Groups](https://github.com/midiaries/datahub/wiki/Glossary#payment-group): groups to which Subjects can be assigned to indicate who should receive payment for their completion of their [Diary](https://github.com/midiaries/datahub/wiki/Glossary#diary) recording goals. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/payment_group_tab/payment_groups_viewer.png)

The Payment Group viewer features a display table with four columns: 
* “Name”: a full name for the Payment Group that is displayed in the Payment Group display and the [Edit Subjects](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#editing-subject-information) 
* “Payment To:” drop-down menu. 
* “Short”: an abbreviated name for the Payment Group that is displayed in the [Summary: Diarist Activity](https://github.com/midiaries/datahub/wiki/Using-the-Report-tab#summary-diarist-activity) table display and the [Subject Details](https://github.com/midiaries/datahub/wiki/Using-the-Subjects-tab#adding-subjects-info) viewer and editor. 
* “Enabled?” :  this column includes a checkbox which indicates if this group is assignable to new Subjects and visible on the Payment Group display table. If the box is unchecked, the Payment Group will no longer be assignable to new Subjects, although any Subject previously assigned that group will not be changed. 
* The fourth column has no header, but includes two icons, a green pencil and red trash can. Click on the green pencil to [edit the Payment Group](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#editing-or-adding-payment-groups), and the red trash can to delete the Payment Group. 

The search bar at the top of the display searches both the “Name” and “Short” columns.  

The toggle switch to the right of the search bar controls if inactive Payment Groups are shown on the display table: if the switch is set to the right, inactive groups are shown, whereas if the switch is set to the left, inactive groups are hidden. 

At the bottom of the display table, there is a button labeled "ADD PAYMENT GROUP" for adding new groups. 

## Editing or adding Payment Groups 

When you click the pencil icon on the Payment Groups display table or click the “ADD PAYMENT GROUP” button at the bottom of the display table, a small popup window with three interactable items will open: 
* A text entry field labeled “Short/Menu Name” for inputting the abbreviated name of the group for display in the display tables and menus mentioned above. 
* A toggle switch labeled “Enabled” or “Disabled,” corresponding to “Enabled?” on the display table. 
* A text entry field labeled “Group name” for inputting the full group name. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/payment_group_tab/payment_group_edit.png)

Click the “SAVE” button at the bottom to save any changes or confirm the addition of a new group, or the “CANCEL” button to discard any changes. 

# Managing Pay Periods 

The Pay Periods tab can be used to create and manage [Pay Periods](https://github.com/midiaries/datahub/wiki/Glossary#pay-period): date ranges affiliated with a particular audio recording goal that can be used to evaluate if Subjects are recording sufficient audio over a given time span to receive payment. Specifically, these ranges are used by the [Summary: Diarist Activity](https://github.com/midiaries/datahub/wiki/Using-the-Report-Tab#summary-diarist-activity) page accessible through the [Reports](https://github.com/midiaries/datahub/wiki/Using-the-Report-Tab) tab. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/pay_periods_tab/pay_period_viewer.png)

The Pay Periods viewer includes a search bar at the top, an [Add Pay Period] button to the right of the search bar, a hide invisible Pay Periods toggle switch, and a display table with five columns: 
* “Start”: The period’s starting date 
* “End”: The period’s ending date 
* “Goal (Min)”: The number of minutes each Subject must record to achieve their goal and be paid for the pay period 
* “Visible?”: this column includes a checkbox which indicates if this period is visible on the Diary Pay Periods display table and by default in the [Summary: Diarist Activity](https://github.com/midiaries/datahub/wiki/Using-the-Report-Tab#summary-diarist-activity) page 

The fourth column has no header, but includes two icons, a green pencil and red trash can. Click on the green pencil to [edit the Pay Period](), and the red trash can to delete the Pay Period. 

The search bar searches the “Start”, “End”, and “Goal (Min)” columns, and accepts any numerical queries, as well as dates entered in the YYYY-MM-DD format (for example, “2024-06-25"). 

## Editing or adding Pay Periods 

When you click the pencil icon on the Pay Periods display table or click the “ADD PAY PERIOD” button at the top of the display table, a small popup window with four interactable items will open: 
* A date entry field labeled “Start Date” for inputting the period’s start date in YYYY-MM-DD format 
* A date entry field labeled “End Date” for inputting the period’s end date in YYYY-MM-DD format 
* A text entry field labeled “Goal”, for entering diarist's recording duration goal in number of minutes (accepts digits only) 
* A toggle switch labeled “Visible?” controlling visibility 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/pay_periods_tab/pay_period_edit.png)

Click the “SAVE” button at the bottom to save any changes or confirm the addition of a new period, or the “CANCEL” button to discard any changes. 

# Managing Users 

The Users tab can be used to create and manage MiDRF Admin Portal [Users](https://github.com/midiaries/datahub/wiki/Glossary#users): members of your research team or project with varying permissions to access and edit the data you are collecting, as well as control the various application settings described in this documentation. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/users_tab/user_viewer.png)

The Users viewer a display table with five columns: 
* “Last”: The user’s last name 
* “First”: The user's first name 
* “Email”: The user’s email address 
* “Role”: The user’s role(s), which controls their application permissions. The built in [User Roles](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#user-roles) are described below. 
* The fourth column has no header, but includes two icons, a green pencil and red trash can. Click on the green pencil to [edit the User](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#adding-or-editing-users), and the red trash can to delete the User. 

The search bar at the top of the display accepts any queries and searches all columns.  

The toggle switch to the right of the search bar controls if disabled Users are displayed on the table: if the switch is set to the right, disabled Users are shown, whereas if the switch is set to the left, only enabled Users are shown. A User may be enabled or disabled through the [Edit User page](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#adding-or-editing-users). If the toggle is set to show disabled Users, a new column appears on the right side of the table, which includes a struck through eye icon for disabled Users. 

At the bottom of the display table, there is an [ADD USER](https://github.com/midiaries/datahub/wiki/Using-the-Manage-tabs#adding-or-editing-users) button. 
 
## User roles 

By default, Users may be assigned any combination of the five roles whose permissions are described in the table below. These roles reflect how user permissions were originally assigned in the MI Diaries project and may be editable in future versions. 

| Tab                    | Basic User | RA/GA | Transcript Manager | Research Manager | Admin |
|------------------------|------------|-------|--------------------|------------------|-------|
| Diaries                | X          | R/W   | Won't load         | X                | R/W   |
| Subjects               | X          | R/W   | Won't load         | X                | R/W   |
| Dictionary             | X          | R/W   | R/W                | X                | R/W   |
| Reports                | X          | R*    | R*                 | X                | R/W   |
| Transcriptions         | X          | X     | R/W                | X                | R/W   |
| Participant Categories | X          | R     | Won't load         | X                | R/W   |
| Pay Groups             | X          | R     | R                  | X                | R/W   |
| Pay Periods            | X          | R/W   | R/W                | X                | R/W   |
| Users                  | X          | X     | X                  | X                | R/W   |

X = No access, R = Read only, R/W = Read and Write/Edit

*For both RA/GAs and Transcript Managers, the reports tab is accessible but doesn’t allow for the download of transcripts. 

## Editing or adding Users 

When you click the pencil icon on the Users display table or click the “ADD USER” button at the bottom of the display table, a small popup window with three interactable items will open: 
* A text entry field labeled “First Name” for inputting the first name of the User. 
* A text entry field labeled “Last Name” for inputting the last name of the User 
* A text entry field labeled “Email” for inputting the email of the User.  
* A drop-down list labeled “Role” which shows a list of all User roles. As multiple roles may be assigned to a single User, each role has a checkbox next to it. 
* A toggle switch labeled “Enabled” or “Disabled.” If set to “Disabled”, the User will not be shown on the display table by default and will not be able to log in. 

![](https://github.com/midiaries/datahub/blob/master/midrf_wiki_assets/users_tab/user_edit.png)

Click the “SAVE” button at the bottom to save any changes and send a User account setup email to the specified email account if the User profile has just been created. Click the “CANCEL” button to discard any changes.  

The setup email will be sent from the email account specified in the [MiDRF Backend environmental settings](https://github.com/midiaries/datahub/wiki/Setting-up-the-MI-Diaries-Research-Framework#backend), which will include an email address in the text of the email also specified in the MiDRF Backend configuration. 