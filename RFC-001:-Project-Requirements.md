***RFC:*** Project requirements

**Primary author(s):** Serdar Senturk

**Created:** 10/12/2021

**Approver(s):** Engin Senturk

### Overview:
A public retrospective tool easy to use for companies and teams. Participants can continuously become better in what they during use our tool. My mission deliver free and easy to use retrospective tool to all persons who working as a team member.

### Design:
***
**System Requirements**
 1. > Functional Properties

   * RESTFul-api will be written to respond to the user's requests on the website.
   * Users will sign up to the system with their e-mail addresses.
   * Users will be greeted with a page describing the system's features on the easyretrospective landing page
   * We publicly offer more features to users at an early stage, apart from other competing systems
   * A membership system should be developed where users will be able to do their membership procedures.
   * Users who are members will be able to use ready-made templates and create a template themselves with the add table option.
   * The user who is a member should be able to provide his own restrictions for the table while creating the table, the columns in the table must be draggable.
   * Tables created by the member must be exportable
   * Tables created by the member must be archival and erasable.
   * With the option to share tables created by the member, the member will be able to invite his own friends.
   * A unique URL must be created for each table.
   * Each table must have an id after creation. A service should be used to generate these ids randomly.
   * A created table, a table to be used by more than one member, a short-link service that will be shared with other users by creating a short-link (with the help of API) will be created.
   * Created tables should be able to restrict whether they can be viewed by other users as public or private by the user.
   * After creating a table, a service should be written that can perform the update and delete operations of the participants.
   * The initial properties selected by the user while creating a table should be viewed by all users and the rules should be transferred to all users.
   * Each column and content in the created table should be actively updated and kept on the server and transferred to other clients quickly from there.
   * In the table, the administrator of the table must be the founder member, if there is no installer, a random administrator must be appointed.
   * There should be a survey feature in the table so that users can present their opinions on a subject.
  * Should be able to set the data to be voted for the surveys to be opened to the participants in the table and the duration of the survey.

 2. > Non-Functional Properties
  * Create a logo that matches the project name  
  * Tables to be prepared in advance should be decided.
  * All tables must have edit, delete, archive features.
  * All tables must have the ability to comment by the relevant participants.
  * The IDs of the templates created by the user can be stored with the help of cookies.
  * Free users can open a maximum of 5 tables in a month.
  * Users should be able to instantly see and respond to the comments posted in the same table, and the latency should be very low
  * The site should have a responsive design. Users should be able to vote easily on the web and mobile, create a table, share their thoughts and organize their work.
  * At least the site should include CSRF and CORS etc. security measures.
  * A simple interface, that is, should be designed to facilitate the application experience.
  * A simple interface for users, that is, it should be designed.
  * Users can send their questions and complaints to a specified e-mail address.
  
**Database ER Diagram**

![db-schema](https://github.com/serdarsenturk/easyretrospective/blob/63d5ecebda8443237897d79677b2d924dced5e84/docs/easyretrospective-ER-diagram.jpeg)
### Revisions:
1. RFC created
2. Update for small changes
3. Added Database Design(ER)
4. Update Database Design(ERD)and writing language 
5. Update Design section 
6. Update Database Design (ER) 