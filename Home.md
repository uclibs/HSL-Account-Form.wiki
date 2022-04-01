**Welcome to the HSL-Account-Form wiki!**
## The following is a representation of the HSL Affiliate Account Form and Logic behind it. 

### General Notes:
-    In many cases, the system copies values from one field to the other, and/or creates new values for the patrons account automatically.
-    Note that the unique number is not incremented, but is random. However, there is a check within the system to insure no duplicate numbers. 

1. Account requested- patron fills out form. 
1. Gets Thank you page.
1. Based on logic in screenshot below, form fields are populated based on user input of form.
- user last name is copied to the password field 
- If user is requesting new- a number is generated automatically using the 988 prefix and more for a total of 8 digits, which is then copied to the “affiliate number” field
- If renewal, the users previous account number is copied to the “affiliate number”
Conditional Logic Diagram:
![Conditional Logic diagram](https://libapps.libraries.uc.edu/main/images/conditionallogic.png)

1. System
Don gets either the “Renewal” or “New” account request based on user’s indication on form. Either the previous id or new generated number is in the record now.
Figure 2: Don either denies or approves
System If approves, email is sent to the generic UCLIT account
Email says account is approved, and please create.
Email includes new or previous account number
If Account can’t be created, click the red button, for denied, email is sent back to Don.
Once account created, indicate by clicking green button in the email.
System Finally, upon clicking created,  an email is sent to Don, and the patron. Both contain the patron’s login and password.
 ![Conditional Logic diagram](https://libapps.libraries.uc.edu/main/images/approvalflow.png)