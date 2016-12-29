#Every Endpoints are accessed with POST
##End Points you can access
* /candidiateNeedsQuiz          
  * This is used to send a candidate their quiz. You need send the candidates E-Mail, the link to the quiz, their temporary password, **AND AN ID of 1.** In that order. An example of an acceptable JSON is below. Please provide them in the order shown with the keys shown. **Keys-> candidateEmail, link, tempPass, id.**

    ```javascript
     "candidateEmail": "example@gmail.com"
     "link": "google.com"
     "tempPass": "asldfkk"
     "id": "1"
    ```

* /canidateNOTCompletedEmail  
  * This is used to send both the candidate and the recruiter an E-Mail that the candidate did NOT take their quiz in the time allowed. You need to send the candidates E-Mail, the recruiters E-Mail, the candidates name, **AND AN ID of 2.** In that order. An example of an acceptable JSON is below. Please provide them in the order shown with the keys shown. **Keys-> candidateEmail, recruiterEmail, candidateName, id.**

    ```javascript
     "candidateEmail": "example@gmail.com"
     "recruiterEmail": "exampleRecuiterEmail@gmail.com"
     "candidateName": "Daniel DropTables"
     "id": "2"
    ```

* /recruiterReturnGradeEmail

   * This is used to send the recruiter an E-Mail that their candidate has completed their quiz and the grade they received. You need to send the recruiters E-Mail, candidates name, and the candidates grade, **AND AN ID of 3.** In that order. An example of an acceptable JSON is below. Please provide them in the order shown with the keys shown. **Keys-> recruiterEmail, candidateName, grade, id.**

    ```javascript
     "recruiterEmail": "exampleRecuiterEmail@gmail.com"
     "candidateName": "Daniel DropTables"
     "grade": "15"
     "id": "3"
    ```