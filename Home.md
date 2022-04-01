# Welcome to the HSL-Account-Form wiki! 
## This page outlines in detail the HSL Affiliate Account Form and Logic behind it. 

### General Notes:
-    In many cases, the system copies values from one field to the other, and/or creates new values for the patrons account automatically.
-    Note that the unique number is not incremented, but is random. However, there is a check within the system to insure no duplicate numbers. 
-    Records are kept of each submission. Each submission can be edited anywhere along the flow, and will trigger the appropriate emails at that level. 

### Process Overview
1. Account requested- patron fills out form. 
1. Gets Thank you page.
1. Based on conditional logic (see screenshot below), form fields are populated based on user input of form.
    * user last name is copied to the password field 
    * If user is requesting new- a number is generated automatically using the 988 prefix and more for a total of 8 digits, which is then copied to the “affiliate number” field
    * If renewal, the users previous account number is copied to the “affiliate number”
![](https://libapps.libraries.uc.edu/main/images/conditionallogic.png)
1. 1st Approver gets either the “Renewal” or “New” account request with fields as above values 
1. 1st Approver either denies or approves
    * If approves, clicks approval in email, which opens up JotForm and indicates whether approval is successful. 
    * email is sent to the generic UCLIT account. Email says account is approved, and please create. This email includes new or previous account number.
    * If Account can’t be created, click the red button, for denied, email is sent back to 1st Approver.
    * Once account created, indicate by clicking green button in the email.
1. When created is registered with system, a final email is sent to 1st Approver, and the patron. Both contain the patron’s login and password.
 ![Conditional Logic diagram](https://libapps.libraries.uc.edu/main/images/approvalflow.png)