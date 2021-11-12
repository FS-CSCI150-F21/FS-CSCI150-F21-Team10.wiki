<h1> Rumii : FS-CSCI150-F21-Team10  </h1> <hr>
<h2> <strong> 1. Introduction </strong> </h2> 

<i> <b> 1.1 Purpose </b> </i>
<p> 
This program is a web based application that allows users to track their utilities, bills, and rent. Then distribute them proportionally between multiple users who are staying under the same household. This wiki serves as a collection of information about the development of this web based application including the features and the purpose of the application. The requirements described later in this wiki are used to further develop the application more and rank task priorities during development.  
</p>
  
<i> <b> 1.2 Scope </b> </i>
<p>
This web application is for anyone with roommates that share house bills with each other. This application tracks and distributes multiple bills between users of the same household. These bills would include: rent, electricity, and internet as examples. Users would have to create profiles and then add each roommate to their household. The user would be prompted to complete a questionnaire to give a rough idea of which bills are needed for that house. For each type of bill the users would input the percentages of how much they pay each month and the bill due date. This application would then add each date onto their google calendars and set reminders for the bills. When one of the roommates pays their share of the bill, the application checks off and updates the payment as received. This will update and display the payment date for all other users in the household to view.</p>
  
<i> <b> 1.3 Definitions </b> </i>  
<p>User - Someone who can create a household by filling out a questionnaire and then adding other users who are using the service to be reminded to pay. </p>
<p>Household - Users that are in the same group and share bills through our services. </p>
<p> Profile - House definition of bills, inhabitance, and financial obligations. </p>
<p> Questionnaire - Profile builder that will automatically generate needed tools for the client and give the user a preset list of bills for their household </p>

<hr> <h2> <strong> 2. Description </strong> </h2>

<i> <b> 2.1 Components </b> </i> 
<p>
There will be two main components that build Rumii. The client is the software that provides the
Web service. The next component will be the database, server side, that will be tied to the client that could be accessed through a network. The two components will be communicating to each other by taking in data as well as grabbing and projecting information to the client from the database. This will be done through the clients user interface. The specifications and utilities used will be specified below. 
</p>

<i> <b> 2.2 The Client </b> </i>  
<p>
The client will be a web application that communicates with the database once logged in to retrieve user specific preferences based on the questionnaire they filled when they create an account. These are the number of people live in that household, types of bills (e.g. PG&E, internet, rental, and others), reminder for bill payments. The client can update their info and edit the information on the household. 
</p>

<i> <b>  2.3 The Database </b> </i>  
<p>
The database will be made containing different bills. The database will save the bill configuration for the house or apartment based off of the questionnaire given during account registration. It will also save the home’s profile for inhabitants and be able to work with some API’s to send reminders and request payments. 
</p>

<hr> <h2> <strong> 3. Requirements </strong> </h2>

<b> <i> 3.1 UI Requirements </i> </b>  
<p> UI Requirements: Login / Create account page, Questionnaire page, Dashboard, User Profile page. </p>
 
<p><b> ID: UIR1 Login </b> 

* <p> <i>Description</i>: The user is prompted with a signup page where they can submit login information such as username, email, phone, and passcode and also could login in through Google Login API. This user data will be stored in the database.<small> </p>

* <p><i>Rationale</i>: Registers the user to be able to use the service and features within Rumii.</p>

* <p><i>Dependency</i>: N/A </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899499466174484/signup.PNG?width=1102&height=676)
</p>

<p><b>ID: UIR2 Questionnaire</b>

* <p><i>Description</i>: Here the user will answer a group of questions to automatically create a profile for the home. The questions range from rental price, number of people in the home, and expected utilities.</p>

* <p><i>Rationale</i>: This will make the customization of the dashboard quicker and more efficient through not needing to manually input this information.</p>

* <p><i>Dependency</i>: UIR1</p>
![](https://media.discordapp.net/attachments/885674266274693167/900899492667195392/Questionnaire.PNG?width=1095&height=676)
</p>

<p><b>ID: UIR3 Dashboard/Homepage</b>

* <p><i>Description</i>: This is the main page that displays the bills/expenses, household members, Google Calendar, and transaction log.</p>

* <p><i>Rationale</i>: Users can view and access different functions of this webpage. </p>

* <p><i>Dependancy</i>: UIR1,UIR2 </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899485851484230/homepage.PNG?width=1118&height=676)
</p>	

	
<p><b>ID: UIR4 Profile Page</b>

* <p><i>Description</i>: Given that the user is registered on the website, a user can view their user profile page if they are logged in. It contains their name, questionnaire that the user filled during account registration, and also an option to change / link payment methods with Paypal.</p>

* <p><i>Rationale</i>: For the user to view their account and edit the questionnaire. </p>

* <p><i>Dependency</i>: UIR3</p>
![ProfilePage](https://media.discordapp.net/attachments/885674266274693167/900899490049957908/profile.PNG?width=1098&height=676)

</p>

<p><b>ID: UIR5 Set Reminders</b>

* <p><i>Description</i>: This is a page where only household manager has permission to access to set reminder for the household members to make payment.</p>

* <p><i>Rationale</i>: User that is household manager can use this function to remind their roommates to pay their portion of bills </p>

* <p><i>Dependancy</i>: UIR3 </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899495800340540/reminder.PNG?width=1097&height=676)
</p>	

<p><b>ID: UIR6 Bills/Expenses Management</b>

* <p><i>Description</i>: This is a page where household manager adjust or edit the bills or expenses of the household .</p>

* <p><i>Rationale</i>: Household manager can adjust the amount or % of household members are paying.  </p>

* <p><i>Dependancy</i>: UIR3 </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899381602041906/billmanagement.PNG?width=1097&height=676)
</p>	

<p><b>ID: UIR7 Make/Request Payment </b>

* <p><i>Description</i>: This is a page where user make payment or request payment </p>

* <p><i>Rationale</i>: This is a function where user pay or request money to another user </p>

* <p><i>Dependancy</i>: UIR3 </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899488019939438/payment.PNG?width=1113&height=676)
</p>	

<p><b>ID: UIR8 Household Management </b>

* <p><i>Description</i>: This page is only accessible by household manager to edit or remove household members </p>

* <p><i>Rationale</i>: A page for household manager to view details or remove household members </p>

* <p><i>Dependancy</i>: UIR3 </p>
![](https://media.discordapp.net/attachments/885674266274693167/900899483544616980/hmanagement.PNG?width=1095&height=676)
</p>	

<i> <b> 3.2 Functional Requirements </b> </i>

<p><b> ID: FR1 </b></p>
 
<b> Household Database </b>  
* <i> Description </i>: The database stores information pertaining to the household from the questionnaire. This data will include household size, type, number of rooms, and utilities that are to be billed for. The database will also include an array holding the user ID's to refer to each Rumii. There will also be a sub-collection for bills to be laid out and include the amount, day that it is due, as well as an array whose index corresponds to the user ID array's.
* <p><i> Dependencies</i>: Firebase Server, FR5 </p>


 <p> <b> ID: FR2 </b> </p> 
<b> User Database </b>

* <i> Description </i>: The database stores data pertaining to the user from the signup page or supplied by google login API. This data will include usernames, Gmail, phone, houseID, and salt/hash data.

* <i>Dependencies </i>: Firebase Server. FR5   


<p><b> ID: FR3 </b></p>
<b> User Profile </b> 

* <i> Description </i>: The user profile will give the user access to the database which contains information like their houseID, bills, and payment information. 
* <i> Dependencies</i>: FR2 


<p><b> ID: FR4 </b></p>
<b> User Sign-up Through Google API </b> 

* <i> Description </i>: Creates a user profile through Google accounts API and will give Rumii access to the users Google Calendar. </small>

* <i> Dependencies </i>: FR9


<p><b> ID: FR5 </b></p>
<b> Questionnaire </b> 

* <i> Description </i> : The questionnaire will be the initial user input that gathers the data
to place in the database for further functionality, and also give the user a household manager role over the household </small> 

* <i> Dependencies </i>: FR9 


<p><b> ID: FR6 </b></p>
<b> Bills </b> 

* <i> Description </i>: Splits each of the bills the household has by user defined percentages for each roommate. </small> 

* <i> Dependencies</i>: FR1 </small>


<p><b> ID: FR7 </b></p>
<b> Google Calendar </b> 

* <i> Description </i>: Using the Google Calendar API in order to gain access and create a google calendar with the other roommates in order to sync bill dates  

* <i>Dependencies</i>: FR6, FR4

 <p><b> ID: FR8 </b></p>
<b> PayPal API </b> 

* <i>Description</i>: Payments for bills through the Paypal API and confirming that the roommate has paid this bill to check it off the list for everyone to see. </small> 

* <i>Dependencies</i>: FR6


<p><b> ID: FR9 </b></p>
<b> Sign-up Page  </b> 

* <i> Description </i>: The landing page after hitting the “Sign-up” button. This will request user input for first and last names, email address, and an account password.  

* <i> Dependencies </i>: FR4

<i> <b> 3.3 Non-Functional Requirements </b> </i>

<p><b> ID: NFR1 </b></p> 
<b> Responsive Web Design </b>

* <i> Description </i>: The layout of a web page should be different and compact when the size of windows has increased or decreased. 

* <i> Rationale </i>: The size of windows would be resized, so responsiveness of the web page should be carefully designed to show all necessary functions and information of the web page regardless of the size of windows. 

<p><b> ID: NFR2 </b></p> 
<b> Account Security </b> 

* <i> Description </i>: Passwords and accounts must be validated through Google API to work efficiently with Rumii.

* <i> Rationale </i>: If the account is not valid Rummi will not be able to connect to its API as well as create an account.

<p><b> ID: NFR 3 </b></p> 
<b> Network/Database connectivity </b> 

* <i> Description </i>: Creating a pipeline/route that connects the UI to the database.

* <i> Rationale </i>:  If there is no efficient connection between the two there is no way to store user data as well as be able to process the backend code from the UI.


<hr> <h2> <strong> 4. Prioritization </strong> </h2> 

<table>
  <tr>
    <th> Week of </th>
    <th> Back-End </th>
    <th> Front-End </th>
  </tr>

  <tr>
    <td>9/26</td>
    <td> -Setup database class with functions for the front-end (Sort different types of expenses)
<br>-Find a database to use (NoSQL) </td>
    <td>  Make layout for: <br>-The web page including wireframes and the prototypes of the login page Wireframe <br>-Questionnaire<br>-Home Page<br>
Then get approval from everyone </td>
  </tr>

  <tr>
     <td>10/3</td>
     <td>Card Sorting activity (Categorize and Standardize Cards)</td>
     <td>Card Sorting activity (Categorize and Standardize Cards)</td>
  </tr>

  <tr>
     <td>10/10</td>
     <td> Research on Firebase </td>
     <td> Start on prototypes </td>
  </tr>
     

  <tr>
     <td>10/17</td>
     <td>Complete Firebase database model</td>
     <td>Continue work on prototypes and class diagrams</td>
  </tr>

  <tr>
     <td>10/24</td>
     <td>Create a route that links the database to the frontend </td>
     <td>Set up login authentication for users to create a profile or login through Google API</td>
    
  </tr>

  <tr>
     <td>10/31</td>
     <td>-Make a function to process and confirm payments with Paypal API <br>-The user knows whether a transaction/payment is made successfully or not via notification</td>
     <td>Create a PayPal linking UI and notification if transaction is successful or not</td>
  </tr>

  <tr>
     <td>11/7</td>
     <td>-Make a function that allows the users to set if a bill or expense is recurring or one-time only<br>-Also use Google Calendar API to allow users to check the bills and expenses on the date to be paid in a calendar-like format</td>
     <td></td>
  </tr>

  <tr>
     <td>11/14</td>
     <td>Calculator-like system needs to be created to split bills between roommates</td>
     <td>Bill distribution between users under the same household</td>
  </tr>

  <tr>
     <td>11/21</td>
     <td>Google Calendar API needs to send out reminders to users that have outstanding bills</td>
     <td>Reminder to pay outstanding bills for users</td>
  </tr>
</table>



<hr> <h2> <strong> 5. Diagrams </strong> </h2> 

<p><b> 5.1 Use Case Diagram </b></p> 

![](https://cdn.discordapp.com/attachments/827666575489368097/908553020353179648/unknown.png)

<p><b> 5.2 Class Diagram </b></p> 

![](https://cdn.discordapp.com/attachments/885674266274693165/908237002963570708/UML_Class_diagram_RUMII.png)

<p><b> 5.3 Firebase Database Model </b></p> 

![](https://cdn.discordapp.com/attachments/885674266274693166/908432000724115516/unknown.png)

<p><b> 5.4.1 Sequence Diagram - Registration </b></p> 

![](https://cdn.discordapp.com/attachments/885674266274693167/908537687819046912/Lab_4_-_Sequence_Diagrams_-_Registration.png)

<p><b> 5.4.2 Sequence Diagram - Questionnaire </b></p> 

![](https://cdn.discordapp.com/attachments/885674266274693167/908537685050789888/Lab_4_-_Sequence_Diagrams_-_Questionnaire.png)




