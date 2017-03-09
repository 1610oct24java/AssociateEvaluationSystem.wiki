List of known bugs in the AES:

* Sometimes when the correct answer is changed for a multiple choice question in the Trainer view, the new answer is made correct and the old one is left correct. The markAllIncorrect endpoint doesn't always do its job. 
* The header does not load in the trainer view.

* Re-entering candidates
   : If an email is already in the database, and you try to register a candidate with that email, the first and last name must match, or an assessment is not created  
   : If a candidate takes more than one assessment, their score will always be N/A  

* File Upload Rest Service successfully uploads the file you specify, however the formatting of Aiken files causes issues if not perfect.