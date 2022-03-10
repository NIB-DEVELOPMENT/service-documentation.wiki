Welcome to the service-documentation wiki!

# Admin User Authentication and Authorization Error Messages

| Service Origin    | Error                                        | Reason                                                                                  | Resolution                                                                                    |
| :----:            | :----:                                       | :----:                                                                                  | :----:                                                                                        |
| Admin Auth/Roles  | User does not have the required permissions  | User's role does not allow access.                                                      | Update user's role if permitted                                                                            |
| Admin Auth        | Invalid username or password                 | Credentials the user entered may be incorrect or an account may not exist for the user. | Determine if account exists. If yes, have user ensure correct credentials enter or reset password         |
| Admin Auth        | Username is required                         | User did not enter username in login form                                               | Have user ensure username entered in form                                                     |
| Admin Auth        | Password is required                         | User did not enter username in login form                                               | Have user ensure password entered in form                                                     |

-------------------

| Service origin    | ENUM                               | Error                                      | Reason                                               | Resolution                                           |
| ----------------- | ---------------------------------- | ------------------------------------------ | ---------------------------------------------------- | ---------------------------------------------------- |
| Bank branches     | BANK\_BRANCHES\_NOT\_FOUND         | No Bank Branches Found                     | No bank branches are found - internally              | None                                                 |
| Claimaint address | INVALID\_ADDRESS\_TYPE             | Invalid address type                       | Invalid address type for a claimaint                 | Choose a valid address type (Mailing or Residential) |
| Claimaint address | START\_DATE\_BEFORE\_CURRENT\_DATE | Start date cannot be before current date   | The beginning date is before the current date        | Choose a later calandar date                         |
| Claimaint address | STATE\_NOT\_WITHIN\_COUNTRY        | This state does not belong to this country | The chosen state is not located in the chose country | Choose a state within the selected country           |
| Claimaint address | STATES\_NOT\_FOUND                 | No States Found                            | No states are found - internally                     | None                                                 |
| Claimaint address | ADDRESS\_TYPES\_NOT\_FOUND         | No Address Types Found                     | No address types found - internally                  | None                                                 |
| Claimaint contact | NO\_COUNTRIES\_FOUND               | No Countries Found                         | No countries found - internally                      | None                                                 |
| Claimaint contact | INVALID\_PHONE\_TYPE               | Phone type is invalid                      | Not a valid phone type                               | Choose a valid phone type (Home, Mobile, Work)       |
| Claimaint contact | NO\_PHONE\_TYPES\_FOUND            | No Phone Types Found                       | No phone types found - internally                    | None                                                 |
| Local office      | LOCAL\_OFFICES\_NOT\_FOUND         | No Local Offices Found                     | No local offices found - internally                  | None                                                 |
| User              | USER\_NOT\_FOUND                   | User not found                             | User not found with inputted nib address             | Ensure that NIB number is correct                    |
| User Local Office | USER\_DTO\_REQUIRED                | User is required                           | User object is required - internally                 | None                                                 |
| User Local Office | LOCAL\_OFFICE\_DTO\_REQUIRED       | Local Office is required                   | Local office is required - internally                | None                                                 |


-----------

<h1 style="text-align:center">Email Service Error Messages</h1>

| Service Origin         | Error                                                       | Reason                                                                                  | Resolution                                                                                    |
| :----                  | :----                                                       | :----                                                                                   | :----                                                                                        |
| Template Upload        | Only files with .html extension are allowed                 | File type upoaded is not html or htm                                                    | Ensure file has .html or .htm extension                                                                          |
| Template Upload        | Something is wrong with the uploaded template               | There is a syntax issue with uploaded html file.                                        | Check the file for errors relating to Jinja syntax (e.g. {{{data.first_name}} has an unexpected curly bracket.)        |
| Template Upload        | A template already exists with that name                    | A html file exists in the template repository with the same name.                       | Choose a different name if existing template is still in use because it then cannot be overwritten.                                               |
| Template Upload        | There are no existing templates                             | The template directory is empty                                                         | Re-upload all required templates.                                                    |
| Template Upload        | Template does not exist                                     | A specific template was not found in the template directory                             | Re-upload the template                                                                        |
| Template Upload        | Template ID is required                                     | Template ID is required when searching for specific templates                           | List all the template to get ID of the template you need       |
| Template Upload        | template_name is required                                   | Name is required for each template uploaded                                             | Enter name in form                                                   |
| Template Upload        | template is required                                        | No template uploaded                                                                    | Upload template                                               |
| Email Request        | email_from is required                                        | Sender email addresses was not sent in email request                                          | Upload template                                               |
| Email Request        | email_to is required                                          | Recipient information was not sent in email request                                          | Information such as recipient email, name, and application type required                                            |
| Email Request        | subject is required                                           | No subjet was sent in email request                                         | Subject required for email                                            |
| Email Request        | template_id is required                                       | Email template ID was not sent in email request                                          | Specify template that the email to be sent with                                             |
| Email Request        | email_address is required for email_to                        | Recipient email addresses was not sent in request                                          | Add email address for recipient                                              |
| Email Request        | data is required for email_to                                | Sender email addresses was not sent in request                                          | Add email address the email is to be sent from                                               |
| Email Request        | Maximum recipients is set to 500. Please reduce the number of recipients for this email request                                   | Too many recipienets for one email request                                         | Split requests, with each having 500 or less recipients                                            |
| Email Send           | Email template not found                                   | Template for email needs to be specified                                         | Add template for email to be sent with                                           |
| API Access     | Application already exist                                 | An attempt is made to generate an access key for an application that exists with the name entered                                        | Verify whether an attempt is being made to generate an access key for an exisiting application. No action neccesary if it is the same application. |
| API Access       | Application does not exist                                   | An attempt is made regenerate key for non-existent application                                      | None                                          |
| API Access       | Api key is not valid                                  | Wrong API access key in application header                                        | Re-check access key or generate new key                                           |
| API Access       | No App-Name found in header                                   | Application name (e.g. ONLINE_CLAIMS) must be in header                                        | Add template for email to be sent with                                           |
| API Access       | No Api-Key found in header                                  | API Access Key missing                                        | Place key in aplication header                                           |
