### Donate

| **Use Case Name**  | Donate                                         |
|--------------------|------------------------------------------------|
| **Actors**         | Customer                                       |
| **Description**    | This use case describes how a customer donates money via the website. |
| **Preconditions**  | Customer has access to the website.<br>Customer has a payment method available. |
| **Postconditions** | Donation transaction is processed and recorded.<br>Customer receives a confirmation message. |
| **Basic Flow** | 1. Customer navigates to the donation button.<br>2. Customer enters the donation amount and payment details.<br>3. Customer submits the donation.<br>4. System processes the payment.<br>5. System records the donation in the database.<br>6. System sends a confirmation message to the customer. |
| **Exception Flow** | . Payment details are invalid:<br>1. System displays an error message.<br>2. Customer re-enters valid payment details.<br>3. Return to Basic Flow step 3. |

### Contact

| **Use Case Name**  | Contact                                        |
|--------------------|------------------------------------------------|
| **Actors**         | Customer, Company                              |
| **Description**    | This use case allows a customer to contact the company via a contact form on the website. |
| **Preconditions**  | Customer is on the website.                    |
| **Postconditions** | Customer's message is sent to the company's contact system. |
| **Basic Flow** | 1. Customer navigates to the contact page.<br>2. Customer chooses way of contact(social media, mail, etc...).<br>3. Customer submits the form.<br>4. System sends the message to the company's contact system.<br>5. System acknowledges receipt to the customer. |
| **Exception Flow** | . User's submitted mail is incorrect:<br>1. System displays an error message indicating required fields are missing.<br>2. Customer completes the required fields.<br>3. Return to Basic Flow step 3. |

### Choose Course

| **Use Case Name**  | Choose Course                                  |
|--------------------|------------------------------------------------|
| **Actors**         | Customer                                       |
| **Description**    | This use case describes how a customer chooses a course from the available list. |
| **Preconditions**  | Courses are available in the database. |
| **Postconditions** | The chosen course is recorded for the customer. |
| **Basic Flow** | 1. Customer browses available courses.<br>2. Customer selects a desired course.<br>3. Customer fills a form. |
| **Exception Flow** | . No courses available:<br>1. System displays a message indicating no courses are currently available.<br>2. Customer returns to browsing or other actions on the site. |

### Browse Courses

| **Use Case Name**  | Browse Courses                                 |
|--------------------|------------------------------------------------|
| **Actors**         | Customer                                       |
| **Description**    | This use case describes how a customer can browse through the list of available courses. |
| **Preconditions**  | Courses are available in the database.         |
| **Postconditions** | Customer has viewed the list of available courses. |
| **Basic Flow** | 1. Customer navigates to the courses page.<br>2. System displays a list of available courses.<br>3. Customer browses through the list. |
| **Exception Flow** | . No courses available(all courses are full).|

### Fill Form
| Use Case Name                 | Fill Form                                           |
|------------------------------|-----------------------------------------------------|
| Actors                       | Customer                                            |
| Description                  | This use case describes how a customer fills out a form on the website. |
| Preconditions                | - Customer chose a course.<br>- Form fields are accessible. |
| Postconditions               | Form data is submitted and processed.               |
| Basic Flow        | 1. Customer chooses a course.<br>2. Customer fills out the form fields.<br>3. Customer submits the form.<br>4. System processes the form data.<br>5. System acknowledges receipt of the form to the customer. |
| Exception Flow               | - Form is incomplete:<br>  - System displays an error message indicating required fields are missing.<br>  - Customer completes the required fields.<br>  - Return to Basic Flow step 3.       |



### Login

| **Use Case Name**  | Login                                          |
|--------------------|------------------------------------------------|
| **Actors**         | Admin                                |
| **Description**    | This use case describes how an Admin logs into the website. |
| **Preconditions**  | Admin has an account with valid login credentials. |
| **Postconditions** | Admin is authenticated and logged into their account. |
| **Basic Flow** | 1. Admin navigates to the login page.<br>2. Admin enters their username(or email) and password.<br>3. Admin submits the login form.<br>4. System authenticates the admin's credentials.<br>5. System logs the admin into their account. |
| **Exception Flow** | . Invalid credentials:<br>1. System displays an error message indicating invalid username or password.<br>2. Admin re-enters their credentials.<br>3. Return to Basic Flow step 3. |

### Accept/Decline Taking Course

| **Use Case Name**  | Accept/Decline Taking Course                   |
|--------------------|------------------------------------------------|
| **Actors**         | Admin                                          |
| **Description**    | This use case describes how an admin accepts or declines a customer’s request to take a course. |
| **Preconditions**  | Customer has chosen a course.<br>Admin is logged in. |
| **Postconditions** | The customer’s course request status is updated. |
| **Basic Flow** | 1. Admin logs in to the website.<br>2. Admin navigates to the course requests section.<br>3. Admin reviews the customer’s course request.<br>4. Admin accepts or declines the request.<br>5. System updates the customer’s course request status.<br>6. System notifies the customer of the decision. |
| **Exception Flow** | . Insufficient information:<br>1. System prompts the admin to request additional information from the customer.<br>2. Customer provides additional information.<br>3. Return to Basic Flow step 3. |

### Modify/Change Courses, Photos, and Texts

| **Use Case Name**  | Modify/Change Courses, Photos, and Texts       |
|--------------------|------------------------------------------------|
| **Actors**         | Admin                                          |
| **Description**    | This use case describes how an admin modifies or changes course details, photos, and texts on the website. |
| **Preconditions**  | Admin is logged in.<br>Courses, photos, and texts exist on the website. |
| **Postconditions** | The website content is updated with the new information. |
| **Basic Flow** | 1. Admin logs in to the website.<br>2. Admin navigates to the content management section.<br>3. Admin selects the course, photo, or text to be modified.<br>4. Admin makes the necessary changes.<br>5. Admin saves the changes.<br>6. System updates the website with the new information. |
| **Exception Flow** | . Display an error message when photo inserted is not of types:PNG,JPG,JPEG.<br>. Display an error message when Admin's added text exceeded a certain amount.<br>. Return to Basic Flow step 4. |

### Add/Remove Volunteers

| **Use Case Name**  | Add/Remove Volunteers                          |
|--------------------|------------------------------------------------|
| **Actors**         | Admin                                          |
| **Description**    | This use case describes how an admin adds or removes volunteers on the website. |
| **Preconditions**  | Admin is logged in.<br>Volunteer data is available. |
| **Postconditions** | The list of volunteers is updated. |
| **Basic Flow** | 1. Admin logs in to the website.<br>2. Admin navigates to the volunteer management section.<br>3. Admin selects the option to add or remove a volunteer.<br>4. Admin enters the necessary details to add or remove the volunteer.<br>5. Admin confirms the action.<br>6. System updates the list of volunteers. |
| **Exception Flow** | |


### Setup Meeting Between Students 
| Use Case Name                 | Setup Meeting Between Students                      |
|------------------------------|-----------------------------------------------------|
| Actors                       | Admin                                               |
| Description                  | This use case describes how an admin sets up meetings between students. |
| Preconditions                | - Admin is logged in.<br>- Student details are available.                    |
| Postconditions               | Meeting is scheduled and notifications are sent to students. |
| Basic Flow        | 1. Admin logs in to the website. <br>2. Admin navigates to the meeting setup section.<br>3. Admin selects students for the meeting.<br>4. Admin schedules the meeting time and date.<br>5. Admin confirms the meeting setup.<br>6. System records the meeting details.<br>7. System sends notifications to the students.      |
| Exception Flow               | . Conflict in schedule:<br>1. System displays a conflict message indicating the time is already booked.<br>2. Admin selects a different time.<br>3. Return to Basic Flow step 4.       |

