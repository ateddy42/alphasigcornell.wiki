## Intended Usage

This website was created to showcase the Iota Chapter (Cornell University) of the Alpha Sigma Phi fraternity. It includes a public portion of the site with a history of the chapter and a list of brothers and officers, as well as information on recruitment.

The main portion of the website is a sign-in page used during rush week to collect contact information and a photo from prospective new members. The information provided is saved in the database, and the brotherhood can later log in and leave comments for each prospective member. The rush chairman can also control a special page during house meetings so that when they are viewing a specific rush, the page mirrors that info and brothers do not have to log in on their devices to view that rush.

## Table of Contents

* [Using the Rush Website for Sign-ins](#signins)
  * [Configuring the browser](#browserConfig)
  * [Registering new sign-ins](#newSignin)
* [Using the Rush Portal - Brothers](#portalBrothers)
  * [Viewing Individual Rushes](#viewRush)
  * [Leaving Comments for Rushes](#commentRush)
* [Using the Rush Portal - Rush Chair](#portalRushChair)
  * [Changing the Question of the Day](#changeQOTD)
  * [Activate/Inactivate Rushes](#inactivate)
  * [Disabling/Enabling Comments for Everyone](#commentAll)
  * [Disabling/Enabling Comments for Individual Users](#commentUsers)
  * [Using the Event Feature](#events)
    * [Disabling/Enabling the Event Feature](#enableEvents)
    * [Recording an Event for a Rush](#recordEvent)
  * [Using Mirror Mode for Rush Meetings](#mirror)
* [Using the Admin Portal - Secretary](#admin)
  * [Adding/Editing Brothers for Main Site](#brothers)
  * [Adding/Editing Officers for Main Site](#officers)

## Using the Rush Website for Sign-ins
<a name="signins"/>

### Configuring the browser
<a name="browserConfig"/>

The website uses a plugin to access the computer's webcam. Since the website is hosted on a shared server, there is no SSL certificate, and most browsers block this access. Here is a workaround:

1. Open Chrome
2. Navigate to chrome://flags/
3. Search for “Insecure origins treated as secure”
4. Enter the URL `http://alphasigcornell.org`
5. Restart Chrome, and the webcam should now work

### Registering new sign-ins
<a name="newSignin"/>

Navigate to http://alphasigcornell.org/rush/, and you should be greeted with a sign-in sheet. Prospective members should follow the prompts to enter their first and last names, as well as various contact information. The final prompt is the Question of the Day, which can be [configured by the rush chair](#changeQOTD) via the Rush Portal.

Click the camera logo to freeze the camera and upload the picture. The page should reload with a message stating whether the sign-in succeeded or encountered an error.

## Using the Rush Portal - Brothers
<a name="portalBrothers"/>

Individual brothers can be given user accounts to login to the website and view individual rushes. This enables them to refresh their memory about who they've talked to, and reach out to ones they haven't had a chance to meet yet. The website for this is http://alphasigcornell.org/rush/all/.

### Viewing Individual Rushes
<a name="viewRush"/>

Brothers can log in to the Rush Portal and see a list of all active rushes. By clicking on the name, they can view contact information for individuals, as well as photos for each time they've signed in.

### Leaving Comments for Rushes
<a name="commentRush"/>

When viewing an individual rush's page, sometimes a text field will appear allowing you to enter a comment for that particular rush. Your name will be displayed along with that comment, and you can edit it at any time. If you do not see this text field, the Rush Chair has either disabled commenting for everyone, or has deemed you irresponsible and disabled commenting for you.

## Using the Rush Portal - Rush Chair
<a name="portalRushChair"/>

The Rush Chair has extra permissions when it comes to using the Rush Portal. They can mark sign-ins as inactive which hides them from the list, change the Question of the Day, configure who can leave comments on rushes, etc. The website for this is http://alphasigcornell.org/rush/all/.

### Changing the Question of the Day
<a name="changeQOTD"/>

To change the Question of the Day, log in to the Rush Portal. You should see a list of all active rushes, as well as a box titled "Rush Chair Settings". Enter a new question in the text field marked "Change Question of the Day", and click `Update` to save. This question will be used for all new sign-ins until it is changed.

### Activate/Inactivate Rushes
<a name="inactivate"/>

If a rush is no longer interested in the house, or someone created a fake sign-in, you can either click the icon next to the rush name on the main page, or view the individual rush and mark them inactive. You can always bring mark them active again by clicking 'View all rushes' on the main page and following one of the above two steps.

### Disabling/Enabling Comments for Everyone
<a name="commentAll"/>

Sometimes the comment feature can be distracting and needs to be turned off. To do this, go to the Rush Portal and click "View Users", then click the toggle next to "Comment feature for rushes". This will disable commenting for all users, and hide all existing comments. If the feature is enabled, all existing comments will reappear, and users will again be able to add comments.

### Disabling/Enabling Comments for Individual Users
<a name="commentUsers"/>

If individual users are not contributing useful comments or cannot be trusted with the feature, you can remove their ability to leave comments. Log in to the Rush Portal and click "View Users", then click the toggle next to their name to remove this ability. They will still be able to see existing comments, but unable to add or change their own.

### Using the Event Feature
<a name="events"/>

The event feature was created to mark down which events a rush attended. This can only be recorded by someone in the 'Rush Chair' user group, and is intended for the Rush Chair to be able to write notes during Rush Meetings without having to maintain a separate spreadsheet.

#### Disabling/Enabling the Event Feature
<a name="enableEvents"/>

Log into the Rush Portal and click "View Users", then click the toggle next to "Event feature for rushes". This will enable/disable adding and viewing of events each rush has attended.

#### Recording an Event for a Rush
<a name="recordEvent"/>

When viewing an individual rush, simply type the name of the event in the text box, then click "Add Event". This will be added to the list of events the rush attended. If necessary, these can be edited in the Admin Portal by the webmaster, but for the most part are not editable.

### Using Mirror Mode for Rush Meetings
<a name="mirror"/>

During Rush Meetings, the Rush Chair might want to mirror whatever rush they're looking at so all brothers can see the same information they're looking at. The website is http://alphasigcornell.org/rush/house/, and the mirroring can be enabled/disabled on the main Rush Portal page, or on individual rushes. There is a setting that can be configured (default 600 seconds, i.e. 10 minutes) to stop showing this information to users. If the page times out during a meeting, the Rush Chair can refresh their page to restart the timer.

## Using the Admin Portal - Secretary
<a name="admin"/>

If the user group `Secretary` has been configured (see [database setup instructions](https://github.com/ateddy42/alphasigcornell#database-users)), users belonging to that group can use the Admin Portal to edit information on the main website. The website for the Admin Portal is http://alphasigcornell.org/admin/.

### Adding/Editing Brothers for Main Site
<a name="brothers"/>

Login to the Admin Portal and click the 'Brothers' model. You should see a list of all brothers, as well as some of their information. Click the "Add Brother" button to create a new brother. Enter their first and last name, hometown, major, and year they will graduate. To include a picture, please make sure it is square and not too large. If no picture is included, the following image will be used:

<img src="https://github.com/ateddy42/alphasigcornell/blob/master/main/static/main/img/no_img.jpg" alt="No Image" width="150">

To hide a brother, simply uncheck the "Active" boolean, and they will be hidden from the main page. Sorting by year is an easy way to see who should be marked inactive when they graduate.

### Adding/Editing Officers for Main Site
<a name="officers"/>

Login to the Admin Portal and click the 'Officers' model. You should see a list of all officers, including the position name, email address, and brother name. Please do not delete these, as they are sorted by ID (not shown on the page). New officers will be shown at the bottom of the list. To hide an officer from the website, uncheck the "Displayed" boolean, and they will no longer appear on the site.