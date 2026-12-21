# -sf30-talentbridge-
Salesforce 30 days challenge

Day 1 :
 I have created salesforce org with my username and created 2 accounts named** Nimbus software** and** Orbit Fintech**.
 I have changed the settings of timezone as Asia/Kolkta.
 I open the company's information to check the salesforce edition and edition ID details.
 <img width="648" height="310" alt="image" src="https://github.com/user-attachments/assets/78c72142-caaa-40de-842b-916b7a65fc44" />


Day 2 :
creation of fields to a custom object and linking the jobs to the accounts and how to create a list view and relationship between the objects such as master-detail, lookup relationships.
Bonus challenge:
Field's label : what I see the field name
API Name : what i can use to access the value.
<img width="1342" height="330" alt="image" src="https://github.com/user-attachments/assets/1585e920-79f3-4d0b-a048-a34412006ad8" />

Day 3 :
learnt about Roll-up Summary field and its relations
Bonus Challenge :
We cannot create a Roll-Up Summary field on Account because the relationship between Account (parent) and Job Opening (child) is a Lookup Relationship, not a Master-Detail Relationship. Salesforce Roll-Up Summary fields work only with Master-Detail relationships.

Day 4 :
Today, I learnt how to write a validation rule for a field, and how to write a formula.
<img width="884" height="524" alt="image" src="https://github.com/user-attachments/assets/70117947-fb6e-446f-9239-f499397f43c0" />
Bonus Challenge : 
ISNEW() ensures that the validation rule blocks only the creation of a new Application for a closed Job Opening.
Without ISNEW(): Existing Applications would also trigger the validation rule when someone edits them, preventing updates to applications that already exist for a job that has been closed.

Day 5 :
learnt about creation of permission set and assign it to a another user and managing the object settings and field security to the application stage field.

Day 6 :
Learnt about Flows and types and created the record triggered flow and how it is affected to the applications and UI of the Flows.
<img width="344" height="484" alt="image" src="https://github.com/user-attachments/assets/3043166e-4b03-491f-99bb-175707db0b95" />

Day 7 :
learnt about how to open apex console and DML operations and difference between insert and database.insert() command and how to identify the debug logs 
<img width="937" height="272" alt="image" src="https://github.com/user-attachments/assets/f7863ee6-7bda-4b0a-bbca-d733686693c5" />
<img width="589" height="488" alt="image" src="https://github.com/user-attachments/assets/36095150-0483-4f00-9881-9339d1ea120f" />

Day 8 :
learnt about MAPS,LISTS,SET datatypes.
String methods- toLower(),trim(),toUpper().
how to write SOQL queries and read the output.

Bonus Challenge :
toLowerCase() converts emails to lowercase, and trim() removes leading and trailing spaces so that duplicate emails can be identified correctly.
A Set stores only unique values, preventing the same duplicate email from appearing multiple times.

Day 9:
Relationship reference(parent -to-child, child-to-parent,__r.
GROUPBY,ORDERBY in SOQL query.
Bonus Challenge :
Decimal minYears = 2;

List<Candidate__c> candidates = [
    SELECT Name, Email__c, Total_Experience__c
    FROM Candidate__c
    WHERE Total_Experience__c >= :minYears
];

System.debug(candidates);

Bind variables separate user-supplied values from the query structure, reducing SOQL injection risks and avoiding manual string formatting.

Day 10 :
learnt about difference between insert, update, delete, upsert, undelete
BONUS CHALLENGE :
Candidate__c priya = new Candidate__c(
    Name = 'Priya S',
    Email__c = 'priya@example.com',
    Total_Experience__c = 3
);

Database.UpsertResult result =
    Database.upsert(priya, Candidate__c.Email__c, false);

System.debug(result.isSuccess());
if (!result.isSuccess()) {
    System.debug(result.getErrors()[0].getMessage());
}

Salesforce finds multiple records matching the same External ID and cannot determine which record should be updated.

If you also enabled the Unique property on Email, Salesforce will prevent you from creating the duplicate in the first place, typically with a DUPLICATE_VALUE error.



