# Web and Mobile Programming
# Project-based Exam-1

## Team Details

### Team - 01
### 1. Harini Reddy Anumandla - 02
### 2. Rahul babu Bichinepally - 04
### 3. Sai Chand Patchala - 27
### 4. Pardha Saradhi Ramineni - 32

## CONTENTS

### 1. Motivation
### 2. Objective
### 3. Introduction
### 4. Features
### 5. Implementation
### 6. Screenshots
### 7. Conclusion
### 8. References

## Motivation:

In today's age of stress and anxiety, Everyone of us needs to inculcate the habit of reading books, Books allow us to escape the stress and anxiety of everyday life by allowing us to immerse ourselves in another world or involve us in a topic we find compelling. 
In this busy digital lifestyle, It is hard to go to a store to find a good book. There are e-commerce websites where we can purchase books but we noticed that there is lack of in-depth categorization of books, reviews from readers and a place to list all our favorites at one place so we are making an effort to create a Web application to provide all these features at one stop for users.

## Objective:
Basically, this application is designed for making it easy to find all the required data about the books in one place. It provides the best user interface with advanced features.

## Introduction:
The book order system is a MEAN stack application that provides detailed information about the books. This application is a collection book details which belongs to different categories such as Mythology, Science Fiction, Horror, Biography/Autobiography, Comic and Graphic Novels.

### API's used: 

* Google books API
* Uclassify API for sentiment analysis

### Features

* Secure Validation and Authentication.
* User preferences and expertise.
* Categorized books.
* Book reviews.
* Book details (“provides basic information about the book like “description, author, publisher and published year”).
* Trusted website to purchase books.
* Responsive UI for the web.
* User-friendly UI.
* Free to explore and easily accessible.

## Implementation: 
Created login and register page, used Mongo DB for the backend to store user data. Provided authentication and validation using MongoDB.
Below is HTML code for the login and register page.  

![image](https://user-images.githubusercontent.com/60243183/86493049-fe942d80-bd3d-11ea-9180-d68efb9808eb.png)

Below is a typescript code for login, register page, and client-server connection.

![image](https://user-images.githubusercontent.com/60243183/86493086-27b4be00-bd3e-11ea-85ef-95469f668a83.png)

## Backend:

Created a cluster in Mongo DB to store data

![image](https://user-images.githubusercontent.com/60243183/86493122-503cb800-bd3e-11ea-8a36-88c5479e6a76.png)

Used Mongo, Expressjs, and Nodejs for server connection. The server hosted on port 3000

![image](https://user-images.githubusercontent.com/60243183/86493173-7bbfa280-bd3e-11ea-9c1c-87670e09a07a.png)

## API call

Below is the HTML code for book categorization. Here we categorized based on the type. provided routing to the view books button where users will get more books of that category.

![image](https://user-images.githubusercontent.com/60243183/86493214-9d208e80-bd3e-11ea-9f28-3e7746211de8.png)

Exported data for categorization

![image](https://user-images.githubusercontent.com/60243183/86493245-c3dec500-bd3e-11ea-9af9-fe3aec39fccd.png)

Imported genres here 

![image](https://user-images.githubusercontent.com/60243183/86493255-d5c06800-bd3e-11ea-852a-78a362e1d58d.png)

Below is HTML code which shows all the books of that category where users can add books to favorites or can view book details.

![image](https://user-images.githubusercontent.com/60243183/86493275-ed97ec00-bd3e-11ea-988d-e2824997df8f.png)

Below is typescript code for the API call

![image](https://user-images.githubusercontent.com/60243183/86493295-06080680-bd3f-11ea-9927-73c73d19a254.png)

Below is service.ts code of API

![image](https://user-images.githubusercontent.com/60243183/86493309-191ad680-bd3f-11ea-9601-900fda2e3b12.png)

In the below code we have taken amazon books API and added routing to the click which routes to amazon books page where users can purchase books.

![image](https://user-images.githubusercontent.com/60243183/86493347-38196880-bd3f-11ea-9111-007ffc2c7343.png)

The below code is a typescript code that provides book details that were extracted from the google books API.

![image](https://user-images.githubusercontent.com/60243183/86493368-48c9de80-bd3f-11ea-8ea4-cde148971058.png)

Uclassify API call for sentiment analysis.

![image](https://user-images.githubusercontent.com/60243183/86493397-6ac36100-bd3f-11ea-8597-fe04d7eeef0f.png)

The below code is the navigation for all the components.

![image](https://user-images.githubusercontent.com/60243183/86493419-80388b00-bd3f-11ea-8cb6-c1d98ff7e579.png)

### Client-Server Connection:

Below we can see the client-server connection between 4200 and 3000 ports. Established a connection successfully.

![image](https://user-images.githubusercontent.com/60243183/86493455-a100e080-bd3f-11ea-805a-3738508792dc.png)

Below is UI for the registration page where all the registered user data will be stored in backend MongoDB.

![image](https://user-images.githubusercontent.com/60243183/86493480-bd048200-bd3f-11ea-95f8-cd50a0c7a926.png)

Below is UI for the login page where the user can only login with registered credentials.

![image](https://user-images.githubusercontent.com/60243183/86493518-d86f8d00-bd3f-11ea-8b8e-904c96028afa.png)

Below is the Welcome page after login.

![image](https://user-images.githubusercontent.com/60243183/86493565-fe952d00-bd3f-11ea-8b82-4599cf70488a.png)

Books based on categories; users can select any category.

![image](https://user-images.githubusercontent.com/60243183/86493584-0fde3980-bd40-11ea-9d5e-9f8af6d45069.png)

Different types of Biography books, users can add books to favorites, can also view book details.

![image](https://user-images.githubusercontent.com/60243183/86493621-2d130800-bd40-11ea-8e8c-a766e015706c.png)

![image](https://user-images.githubusercontent.com/60243183/86493633-3bf9ba80-bd40-11ea-9183-01eaa35a1ded.png)

Added alert messages after adding books to favorites.

![image](https://user-images.githubusercontent.com/60243183/86493661-59c71f80-bd40-11ea-943a-597c756d7c8f.png)

Favorites page where users can view or delete book from favorites.

![image](https://user-images.githubusercontent.com/60243183/86493704-7fecbf80-bd40-11ea-81e0-ce72773b8781.png)

* View details page where user can view book details
* Here Buy book option helps to purchase a book from amazon website
* Preview option gives information about reviews

![image](https://user-images.githubusercontent.com/60243183/86493715-91ce6280-bd40-11ea-91bc-a90c1382612a.png)

Here User can buy the book from amazon

![image](https://user-images.githubusercontent.com/60243183/86493764-c0e4d400-bd40-11ea-99ce-0a430ce04c1d.png)

The below page is the google book reviews page.

![image](https://user-images.githubusercontent.com/60243183/86493824-00abbb80-bd41-11ea-8374-5808b09a458b.png)

Uclassify API result shows the book is good based on the description 

![image](https://user-images.githubusercontent.com/60243183/86493849-1c16c680-bd41-11ea-8a9c-520e2454cf63.png)

## Conclusion: 

Developed a MEAN stack application called ‘Book Order System’ by using google books API and added sentiment analysis based on book description by using uclassify API. This application provides basic details about books with different categories and also users can purchase books from the most trusted sites. Here we have implemented our knowledge in designing UI, using Mongo DB as a backend for user login/register authentication and API calls. This application is user friendly.

## References:

* https://www.w3schools.com/
* https://jasonwatmore.com/post/2018/06/14/nodejs-mongodb-simple-api-for-authentication-registration-and-user-management
* https://www.techiediaries.com/angular/angular-8-7-tutorial-example-rest-api-httpclient-get-ngfor/
























