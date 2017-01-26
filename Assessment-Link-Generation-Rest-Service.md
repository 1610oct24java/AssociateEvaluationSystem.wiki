#Assessment Generation  
**endpoint: "user/RandomAssessment"**  

This endpoint generates an assessment based on a JSON object with the following parameters:  
**category** : The category of the assessment(SDET, .NET, Java).    
**mcQuestion** : The number of multiple questions to be in the assessment.  
**msQuestion** : The number of multiple select questions to be in the assessment.  
**ddQuestion** : The number of drag and drop questions to be in the assessment.  
**csQuestion** : The number of code snippet questions to be in the assessment.  
**link** : The link is left blank when calling this endpoint. The service will return this same object, but with the Link to the assessment here.  
**userEmail** : The userEmail is the email of the candidate to whom the generated assessment should be assigned.  

{  
    category    : "Java",  
    mcQuestions : "4",  
    msQuestions : "4",  
    ddQuestions : "2",  
    csQuestions : "1",  
    link        : "",  
    userEmail   : "candidateEmail@gmail.com"  
}   

#Link Generation  
**endpoint: "rest/link"**  

This endpoint generates a link based on an assessment.  
It takes an assessment object in the request and returns a String that is  link to the assessment.  