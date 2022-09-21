## Front-end documentarion (Valentina viveros)

### **a. What is the Feedback functionality and how does it work?**

The Feedback functionality consists of allowing certain users to provide feedback on the information entered by other users in MARLO-AICCRA so that they can make the necessary corrections. To allow this, you must first be activated as an administrator user so that feedback can be made, so we must go to the upper right corner where it says "System Admin" and click.

From there, a menu appears on the left where we must click on “PTF Parameters”.

![image](https://user-images.githubusercontent.com/17478511/191535964-6daf8516-8318-43c7-a295-a29832c59a29.png)


Now you must click on the "AICCRA" option, when it is displayed, the "Specifities" option appears, which you must click.

Once there, search for “feedback_active” and select “Yes”.
![image](https://user-images.githubusercontent.com/17478511/191535826-ed51d9b4-1871-4236-8e33-e28fe41a828b.png)


Already having the functionality activated, then the fields whose feedback can be generated must be activated, these are entered by hand in the database in a table called "feedback_qa_commentable_fields".

![image](https://user-images.githubusercontent.com/17478511/191535791-b92b6073-00fb-4b1f-a085-81a364a9d777.png)


Once activated in the database, they will be reflected in the interface. 
![image](https://user-images.githubusercontent.com/17478511/191535761-86fb5e8a-62d8-4a81-8bcc-c07ef18afaa0.png)


Now, there are 3 types of users who can use this functionality, these are divided into: 

• Users who can comment: They are those who can leave comments in the fields that they think need feedback. This user can add as many comments as they want in a field.

![image](https://user-images.githubusercontent.com/17478511/191535688-71060d31-a501-43b8-9785-1573e76b5eca.png)


• Users who can respond: They are those who can respond with a status, be it “agree”, “disagree” or “clarification needed” and at the same time respond to the comment as such.

![image](https://user-images.githubusercontent.com/17478511/191535652-984b15e7-1573-494c-b24f-a1713d617be4.png)


Once a state is selected and answered, it would look like this.

![image](https://user-images.githubusercontent.com/17478511/191535621-962dc98b-749b-4cf3-be01-71d20ca65b5d.png)


• Users who can comment and reply: These are the users who can make comments and reply to them. Its interface looks like this.

![image](https://user-images.githubusercontent.com/17478511/191535571-f7a9d0b3-c27c-4573-b69d-d42691b965f9.png)


Finally, there are also the states of the comment icons so that users know if there are no comments, if there are pending or if they are resolved, at the beginning of the window there is a box that makes this clear to users.

![image](https://user-images.githubusercontent.com/17478511/191535519-9097823a-9239-4eb7-ae0b-ca57ca42dbba.png)



### **b. Location** 
This functionality is located in the “aiccra-QA” branch and is still being developed there.



### **c. Files**
The files that contain the functionality are the following: 

• Main FTL: projectContributionCrp.ftl. Path: D:\MARLO\MARLO\marlo-web\src\main\webapp\WEB-INF\crp\views\projects\projectContributionCrp.ftl 

• JS: projectContributionCrp.js. Path: D:\MARLO\MARLO\marlo-web\src\main\webapp\crp\js\projects\projectContributionCrp.js 

• CSS: global.css. Path: D:\MARLO\MARLO\marlo-web\src\main\webapp\global\css\global.css 

• FTL that contains the macros: forms.ftl. Path: D:\MARLO\MARLO\marlo-web\src\main\webapp\WEB-INF\global\macros\forms.ftl




### **d. Macros** 
Feedback macros are found in the file “”forms.ftl”. The only 2 macros that are being used for this functionality are: 

• qaPopUpMultiple: This macro creates the pop-up and inside calls a list of the comments that should be displayed, for this the other macro “qaCommentReplyBlock” is called.

![image](https://user-images.githubusercontent.com/17478511/191535270-03532e17-2441-424b-8a6e-fdaac2c59f84.png)


• qaCommentReplyBlock: This macro creates the comment block that contains states and to reply to the same comment, it also has a button to add more comment blocks.

![image](https://user-images.githubusercontent.com/17478511/191535209-414fad22-f70a-4890-9c05-a3d09ee2c7f9.png)


and. Functions In the JS file “projectContributionCrp.js” are the functions that make the Feedback come to life. Their functions are shown and explained below. 

• getQAComments(): AJAX is used to query existing comments asynchronously.

![image](https://user-images.githubusercontent.com/17478511/191535155-c15462d0-4816-492b-8735-222aaffcd76d.png)

Comments come with this structure.

![image](https://user-images.githubusercontent.com/17478511/191535126-342f2845-5907-4a3d-8d13-dde002180132.png)

• loadQACommentsIcons(): Once the comments have been brought with “getQAComments()”, the “feedback_qa_commentable_fields” of the database are consulted in order to display the icons where comments can be made.

![image](https://user-images.githubusercontent.com/17478511/191535069-c8487771-2bcf-4f4e-b4ce-7cf22fae65c0.png)


• showQAComments(): This fulfills the function of enabling the icons that must be shown in order to give them feedback. Here the icons are also changed according to the state they meet.

![image](https://user-images.githubusercontent.com/17478511/191535042-a3e5aec0-b52b-4a4a-bac4-7ef0a1e29503.png)


• loadCommentsByUser(): What this function does is update the information contained in the pop-up, that is, its due comments and replies, depending on whether they should be editable or readable.

![image](https://user-images.githubusercontent.com/17478511/191535018-5f21566f-e474-4c17-8751-47164ede03fc.png)


• saveQAComment(): AJAX is used to save the comment and within the success the updated comments are brought again, it loads the comments within the pop-ups and shows the icons with their proper states.

![image](https://user-images.githubusercontent.com/17478511/191534984-a09bef87-5505-4b52-9180-c97f9c87638f.png)


• saveFeedbackReply(): AJAX is used to save the reply and the updated comments and replies are brought back to load the pop-up with this information.

![image](https://user-images.githubusercontent.com/17478511/191534943-5b2772f5-5d8c-4beb-97ad-a33e49a123e8.png)


• saveCommentStatus(): AJAX is used to save the comment status and the pop-up is properly updated.

![image](https://user-images.githubusercontent.com/17478511/191534865-d4e0ef6e-3b3a-4109-8bbc-0d8ad41f1730.png)


• hideShowOptionButtons(): Depending on the state that the user chooses when making a reply, it will hide/show buttons as well as color the comment and reply boxes.

![image](https://user-images.githubusercontent.com/17478511/191534830-a1744627-6074-44a1-af76-2d63010317d3.png)


• $('img.qaComment'): Detects the click event of the comment icon, which makes it show the pop-up to make comments.

![image](https://user-images.githubusercontent.com/17478511/191534796-6f9fece0-bda8-4ff6-a88e-ba1e3712e5bc.png)


• $('div.closeComment'): Detect the click event of the X button to close the pop-up window.

![image](https://user-images.githubusercontent.com/17478511/191534765-58153d29-9b52-4c3d-8f81-6bc831a8c2dc.png)


• $('div.sendCommentContainer'): Detects the click event of the button to save the comment made. This validates that it is not an empty comment, if so it outlines it in red.

![image](https://user-images.githubusercontent.com/17478511/191534734-0cbd1877-1ac9-4f41-8386-d6c1581663e9.png)


• $('img.disagreeCommentBtn'): Detects the click event of the “disagree” button to save this state and open a box to reply.

![image](https://user-images.githubusercontent.com/17478511/191534696-16c08488-6732-4318-8d2a-764a7349cc95.png)


• $('img.agreeCommentBtn') Detects the click event of the “agree” button to save this state.

![image](https://user-images.githubusercontent.com/17478511/191534643-d6d004c4-a9fc-4a54-b5c7-3c1d14fdc91f.png)


• $('img.clarificationCommentBtn'): Detects the click event of the “clarification needed” button to save this state and open a box to reply.

![image](https://user-images.githubusercontent.com/17478511/191534543-e546ce09-07f4-4f4c-98b8-10c2462df21f.png)


• $('img.replyCommentBtn'): Shows the reply block and hides the status options.

![image](https://user-images.githubusercontent.com/17478511/191534441-8d16dd0a-1b37-44c2-8463-3782e657f4d0.png)

• $('div.sendReplyContainer'): Detects the click event of the button to save the reply made. This validates that it is not an empty reply, if so it outlines it in red.

![image](https://user-images.githubusercontent.com/17478511/191534390-179d1b25-5c96-4d2b-9247-a5dba16a3f96.png)

• $('div.addCommentContainer'): Detects the click event of the button to add a new comment block where you can make a comment, put a state and make a reply.

![image](https://user-images.githubusercontent.com/17478511/191534345-9ac46938-6c89-432e-a970-76c2fccf223b.png)



## Backend information

### Related tables:

- feedback_qa_commentable_fields

![image](https://user-images.githubusercontent.com/17478511/191544591-d1b77af0-0c93-4e62-a650-6a074b3e0584.png)

- feedback_qa_comments

![image](https://user-images.githubusercontent.com/17478511/191544672-1c5c248a-1ff9-420e-84ac-45ce3ab5fe79.png)

- feedback_qa_replies

![image](https://user-images.githubusercontent.com/17478511/191544739-45506d7f-e7fc-45ee-9899-aa690e2ce0fd.png)

- feedback_statuses

![image](https://user-images.githubusercontent.com/17478511/191544804-fff1414f-cc96-40e4-87cc-6a0c207640b0.png)

- feedback_permissions

![image](https://user-images.githubusercontent.com/17478511/191544862-1f580753-9b02-4bad-8f29-d383a8799c22.png)

- feedback_roles_permissions

![image](https://user-images.githubusercontent.com/17478511/191544914-52cd055d-3935-4c52-ae37-806435e64348.png)




### General Permissions:
Variables in BaseAction.java Class:
   
- **canLeaveComments()**

    Validate if the user has a role that allows leave initial comments  

    @return true if the user can leave draft comments

- **canApproveComments(Long projectID)**

    Validate if the current user can approve feedback draft comments

    @param projectID

    @return yes if the user has a role that allows approve comments

- **canManageFeedback(Long projectID)**

   Validate the user permission to replay or react to a comment 

   @param projectID

   @return true if the current user rol is PL or PC

### Feedback specificities

- feedback_active: *Enable feedback functionality*
- feedback_clarification_needed_active: *Enable Clarification needed button*

![image](https://user-images.githubusercontent.com/17478511/191537029-01834791-66eb-4d99-b105-ebb2763fb9af.png)


### Services

**get**
- feedbackComments
- feedbackComments2
- getCommentStatus

**delete**
- deleteComment
- deleteReply
- feedbackParent
- feedbackReplies

**save**
- saveFeedbackComments
- saveFeedbackReply
- saveCommentStatus


# Feedback Enum Files
- **Feedback Status Enum / _FeedbackStatusEnum.java_**: contains the information of the feedback status table
