This project was made for studies for practicing CQRS design pattern in ASP .NET Core.  
Theme for this project is a news API and website.

Features:
* Code-First designed database, with server-side validation
* Client-side validation with annotations
* Status code and exception handling for all cases
* Authorization, you must log in to access all endpoints, encrypted user token that expires after 15 minutes
* Search filters and pagination
* Email sending when a new article is created (mailing list disabled due spam, but the code is in the comments)
* Detailed Swagger specification

You can find Swagger specification at `/swagger` when you run the API.