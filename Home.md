<h1> Rumii : FS-CSCI150-F21-Team10  </h1> <hr>
<h2> <strong> 1. Introduction </strong> </h2> 

<i> <b> 1.1 Purpose </b> </i>
<p> 
This program is a web based application that allows users to track their utilities bills or rental, then distribute them between multiple users who are staying under the same household proportionally. This wiki serves as a collection of information about the development of this web based application including the features, and the purpose of the application. The requirements described later in this wiki are used to develop the application more and rank the priorities on tasks during development.  
</p>
  
<i> <b> 1.2 Scope </b> </i>
<p>
This web application is for anyone with roommates that share house bills with each other. This application tracks and distributes multiple bills between users of the same household. These bills would include whichever the user needs to manage including: rent, electricity, and internet as examples. Users would have to create profiles and then add each roommate to their household. A questionnaire would be asked to give a rough idea of which bills are needed for that house. For each type of bill the users would input the percentages of how much they pay each month and the bill due date. This application would then add each date onto your google calendar and set reminders for the bills. When one of the roommates pays their share of the bill, the application checks off and updates the payment as received. This will update and display the payment date for all other users in the group to view.</p>
  
<i> <b> 1.3 Definitions </b> </i>  
<p>User - Someone who can create a household by filling out a questionnaire and then adding other users who are using the service to be reminded to pay. </p>
<p>Household - Users that are in the same group and share bills through our services. </p>
<p> Profile - House definition of bills, inhabitance, and financial obligations. </p>
<p> Questionnaire - Profile builder that will automatically generate needed tools for the client. </p>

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
The database will be made containing the different bills. If in a house, bills for water, gas,
garbage, electricity, and gardening. If in an apartment, bills for gas, parking spaces, and electricity. The database will save the bill configuration for the house/apartment based off of the questionnaire given in profile building. It will also save the home’s profile for inhabitants and be able to work with some API’s to send reminders, and request payments. 
</p>

<hr> <h2> <strong> 3. Requirements </strong> </h2>

<i> <b> 3.1 UI Requirements </b> </i>  
<p>UI Requirements: Login / Create account page, Questionnaire page, Dashboard, User Profile page.</p>
*<p><b>ID: UIR1 Login</b>
<small>
<p>Description: The user is prompted with a login page where they can put login information such as first name, last name, email, and passcode and also could login in through Google. This will be stored in the database.</p>
<p>Rationale: Registers the user to be able to use the service and features within Rumii.</p>
<p>Dependency: N/A </p>
</small>
</p>

* <p><b>ID: UIR2 Questionnaire</b>
<small>
<p>Description: Here the user will answer a group of questions to automatically create a profile for the home. The questions range from rental price, number of people in the home,  and expected utilities.</p>
<p>Rationale: This will make the customization of the dashboard quicker and more efficient through not needing to manually input this information.</p>
<p>Dependency: UIR1</p>
</small>
</p>

* <p><b>ID: UIR3 Dashboard/Homepage</b>
<small>
<p>Description: This is the main page that displays the bills/expenses, household members, Google Calendar, and transaction log.</p>
<p>Rationale: Users can view and access different functions of this webpage. </p>
<p>Dependancy:UIR1,UIR2 </p>
</small>
</p>	

	
* <p><b>ID: UIR4 Profile Page</b>
<small>
<p>Description: Given that the user is registered on the website, a user can view their user profile page if they are logged in. It contains their name, questionnaire that the user filled during account registration, and also an option to change / link payment methods with Paypal.</p>
<p>Rationale: For the user to view their account and edit the questionnaire. </p>
<p>Dependency:UIR3</p>
</small>
</p>

<i> <b> 3.2 Functional Requirements </b> </i>

* <p> ID: FR1 
<b> Household Database </b>  
<small> Description: The database stores all of the data used in the questionnaire. This data will include household size, number of rooms or utilities that are to be billed for. Including differentiating between housing styles (I.E. apartments, houses, condominiums, etc.) </small> 
<small> Dependencies: My SQL Server </small>
</p>

* <p> ID: FR2 
<b> User Profile Database </b>
<small> Description: The database stores all of the data used on the signup page. This data will include first and last names, Gmail, and passwords. </small>  
<small>Dependencies: My SQL Server </small>  
</p> 

* <p> ID: FR3
<b> User Profile </b> 
<small> Description: The user profile will give the user access to the database which contains information like their household, bills, and payment information. </small>
<small> Dependencies: FR2 </small>
</p>

* <p> ID: FR4
<b> User Sign-in Through Google API </b> 
<small> Description: Creates a user profile through Google accounts API and will give Rumii access to the users Google Calendar. </small>
<small> Dependencies: FR2 </small>
</p>

* <p> ID: FR5
<b> Questionnaire </b> 
<small> Description: The questionnaire will be the initial user input that gathers the data
to place in the database for further functionality </small> 
<small>Dependencies: FR1 </small>
</p>

* <p> ID: FR6
<b> Bill Distribution </b> 
<small> Description: Splits each of the bills the household has by user defined percentages for each roommate. </small> 
<small> Dependencies: FR1, FR2 </small>
</p>

* <p> ID: FR7
<b> Google Calendar </b> 
<small> Description: Using the Google Calendar API in order to gain access and create a   google calendar with the other roommates in order to sync up bill dates </small> 
<small> Dependencies: FR3, FR4 </small>
</p>

* <p> ID: FR8
<b> Processing and Confirming Payments </b> 
<small> Description: Payments for bills through the Paypal API and confirming that the roommate has paid this bill to check it off the list for everyone to see. </small> 
<small> Dependencies: FR2, FR3 </small>
</p>

* <p> ID: FR9
<b> Sign-up Page  </b> 
<small> Description: The landing page after hitting the “Sign-up” button. This will request user input for first and last names, email address, and an account password. </small> 
<small> Dependencies: FR2 </small>
</p>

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
<br>-Find a database to use (MySQL) </td>
    <td>  Make layout for: <br>-The web page including wireframes and the prototypes of the login page Wireframe <br>-Questionnaire<br>-Home Page<br>
Then get approval from everyone </td>
  </tr>

  <tr>
     <td>10/3</td>
     <td>Create a route that links the database to the frontend </td>
     <td>Set up login authentication for users to create a profile or login through Google API </td>
  </tr>

  <tr>
     <td>10/10</td>
     <td>-Make a function to process and confirm payments with Paypal API <br>-The user knows whether a transaction/payment is made successfully or not via notification</td>
     <td> Create a PayPal linking UI and notification if transaction is successful or not</td>
  </tr>
     

  <tr>
     <td>10/17</td>
     <td>-Make a function that allows the users to set if a bill or expense is recurring or one-time only<br>-Also use Google Calendar API to allow users to check the bills and expenses on the date to be paid in a calendar-like format</td>
     <td></td>
  </tr>

  <tr>
     <td>10/24</td>
     <td>Calculator-like system needs to be created to split bills between roommates</td>
     <td>Bill distribution between users under the same household</td>
    
  </tr>

  <tr>
     <td>10/31</td>
     <td>Google Calendar API needs to send out reminders to users that have outstanding bills</td>
     <td>Reminder to pay outstanding bills for users</td>
  </tr>

  <tr>
     <td>11/7</td>
     <td></td>
     <td></td>
  </tr>

  <tr>
     <td>11/14</td>
     <td></td>
     <td></td>
  </tr>

  <tr>
     <td>11/21</td>
     <td></td>
     <td></td>
  </tr>
</table>



<hr> <h2> <strong> 5. Diagrams </strong> </h2> 

![](https://cdn.discordapp.com/attachments/885674266274693165/890758724782809118/CSCI_150__Class_Diagram_.png)




