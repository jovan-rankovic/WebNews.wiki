This project was made for studies for practicing CQRS design pattern in ASP .NET Core.  
Theme for this project is a news service and website, API and Web applications. 

Features:
* Code-First designed database, with server-side validation
* Client-side validation with annotations
* Authorization, you must log in to access all endpoints, encrypted user token that expires after 15 minutes
* Search filters for every entity, pagination for users and roles
* Email sending when a new article is created (mailing list disabled due spam, but the code is in the comments)
* CRUD for articles, comments, categories and hashtags in the web application
* Custom layout and pages for the web application
* Correct status code responses
* Detailed Swagger specification

You can find Swagger specification at `/swagger` when you run the API.