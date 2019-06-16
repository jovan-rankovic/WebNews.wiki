Tools needed to run and test this project:
* Visual Studio 2019
* SQL Server 2017 Express
* SQL Server Management Studio 17
* Postman / Insomnia

***

After you install the tools:
1. Make a database named _WebNews_ in SQL Server Management Studio 17
2. Open _WebNews.sln_ in Visual Studio 2019
3. Set dropdown lists, both above for the project and below in the Package Manager Console, to **EfDataAccess**
4. Run `Update-Database` command in Package Manager Console
4. Generate initial data by running the _Console_ application
5. Run the apps and start testing with Postman, Insomnia or a web browser

***

Useful tips:
* To use the API, you need to generate a token at `/api/auth` by sending valid email and password from the body as **form-data** in your POST request, and then put it in the header, named as **Auth**, for all other requests
* To disable pagination, add `?pagenumber=0` to your GET request
