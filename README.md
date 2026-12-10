# API-7
API: Verify login (Post)
I tested the verifyLogin endpoint on Automation Exercise using Postman. Even though the documentation lists email and password as parameters, I sent them as form-data in the request body since it is a POST request. As shown in my screenshot, the request went through and returned a 404 User not found response because the test email was not registered yet.
