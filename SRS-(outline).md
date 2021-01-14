## Software Requirements Specification for Minion
***
**Prepared by**
*  Fahimuzzaman - 1711312042
* SHAD SHAHRIAR ARNOB - 1711356642 <br> <br>


**North South University** <br>
**Software Engineering (CSE - 327)** <br>
06 January 2021


## Revision History
| Revision          |Author(s) |Date |
| --------------- | --------------- | --------------- |
| 1.0 | Fahimuzzaman| 20-12-2020|
| 2.0 |     Shad Shahriar Arnob| 24-12-2020|
| 3.0 |      Fahimuzzaman | 06-01-2021|











# Chapter 1
## Introduction
### 1.1 Purpose
Hiring a maid or driver could soon get more complicated. The householder and car owner may have to issue an appointment letter that clearly lists employment terms and conditions. To make the whole process easier and faster, we have developed an “Online Household Staff Hiring Service.” Here the visitors will see the review and the information of the drivers and maids, and they can hire them through the website. And the user will also be able to give a review of their maids and drivers. Our mission is to connect the client and service provider anywhere in the corresponding city with an internet connection. Each user can create their profile and keep it updated to date with their work experience and achieved ratings. Clients can also search up any registered maid or driver and contact them when necessary. "Minion" is a web application built with the latest technologies, promising to provide a secure and optimized platform for both clients and workers.
### 1.2 Intended Audience
Our main target is to give a user best experience and to get all the service in one place who don’t want any hassle for his daily lifetime. <br>
**Targeted Audience:**
* General People
* Developers
* Project Testers
* Marketing Department
### 1.3 Intended Use
* **General People**  <br>
A user will need to log in. Then he will see an interface to find Diver, Maid, Book Reading, Tuition, Donation, Food Delivery. At driver site user will select a driver for hire.
* **Developers:** <br>
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.
* **Project Testers:** <br>
Testers can use this SRS to test the software as per requirements. This will make the testing more organised as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

* **Marketing Department:**<br>
Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how this features will help the clients or users.
### 1.4 Product Scope
A user will post for a job of driver, and the driver will bid for that job. From there user will select a driver. By this way he will also able to get the other services. At driver site a driver will login and will see the posted job then he will bid for that.
* **Advantages:** <br>
a) Separate dashboard for client and service provider<br>
b) Job posting <br>
c) Multi-Category Jobs <br>
d) Job bidding system<br>
e) Private Communication Platform<br>
f) User Rating and Feedback<br>
g) Secure Payment Gateways<br>
f) Payment Automation

### 1.5 Risk Definition
* For unstable network connection, conversation between User and doctor can be disrupted.
* Too many server request is not controllable for the server.
* Too much user at a same time can cause server traffic.
* **Limitations:** <br>
a) For IOS user they may face full website’s information displaying problem.<br>b) For being of first version it’ll work in a specifying area.<br>
c) It’ll not support in a "feature mobile".<br>
d) For being of first version we may not able to verify all the users at a time.
# Chapter 2
## Overall Description

## 2.1 User Classes and Characteristics
![Figure](https://github.com/Fahimuzzaman1711312/Minion/blob/main/Screenshot%202021-01-06%20at%202.37.06%20PM.png)


## 2.2 User Needs

## 2.3 Operating Environment

Operating environment for Minion service is as listed below:<br>

* **Operating system: **Any kind of OS which supports browsing.
* **Database:** MySQL.
* **Platform:** PHP, Bootstrap Framework.

## 2.4 Constraints
* We have to develop the application in HTML and PHP.
* The developed system must work in the client’s operating environment, which is Windows or OS X.
* We have to finish the project within 2 months.
## 2.5 Assumptions

* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection .
* Users are familiar with web browsing and can interact with website

### User
a.Now a day everyone is so much busy with their works. That's why everyone wants to find a suitable worker to get help in their life. This website is for hiring the best Driver and Maid.<br>
b.If a user wants a Drive, he will find that many verified Drivers with the review from their previous jobs. They also will able to see their address, salary, gender, ID number. That's why they will find a trusted and comfortable driver.<br>
c.If a user wants a Maid, he will find that many verified Maids with the review from their previous jobs. They also will able to see their address, salary, gender, ID number. That's why they will find a trusted and comfortable Maid.<br>

### Driver
a.Finding a good driver is not easy. If someone find good and budget driver, it will be so useful for him.<br>
b. There will be no issue for salary ,bonus or tips. Because everything will be fixed from the beginning.<br>
c.Driver will get his job by his following review. Thas why drivers will need to give a good service to get a good review.<br>

### Maid
a. The potential maid you are bringing is a TOTAL STRANGER. As much as you think you can trust thisperson based on references, assurance by the agency, background check e.t.c, the fact remains that, you aremeeting this person for the first time, and are about to let the person into your home. Therefore, attention must be given to everything, the same way you will guard your most prized possessions, until you get to that point when you can be comfortable.<br>
b. Every home is DIFFERENT. While experience is a bonus, please have in mind that your home is dif-ferent. For you to assume that because this person has worked in ten houses before, so she will automaticallyknow what to do and how to operate won’t be to your benefit. Your maid has to be taught.<br>
c. The person to be hired is out to PROVE a point. So do not be impressed just by looking at her alone.She came prepared to put her best foot forward. It’s up to you to dig deep and find out what she could be hiding.<br>
d. NO AGENCY/AGENT can do the validation work for you. No matter how much they try, they can’t. Youneed to be fully involved in the validation process by asking questions. Further to this, I also would suggestthat you interview your maid in the absence of the agent who brings her, to prevent a situation where theagent starts helping her answer questions and covering up information
## 2.6.System
**Benefits:** <br>
a. Having better knowledge in English will make user more understandable all features.<br>
b. Using google map service make user more comfortable and understandable.<br>
c. Using smartphone may have a good choice for user.<br>
**Drawback:** a. Low data service may be interrupted.<br>
b. Using different maps on different devices may cause difficulties.

**Feature:** <br> <br>
**Use Case:** Post a job<br>
**Actor:** User<br>
**Type:** Primary<br>
**Trigger:** The user selects a job and clicks on apply.<br>
**Purpose:** To get their desire job easily.<br>
**Overview:** The user will view about their feedback and contact with each other for their desire work, which file will be stored in the database.<br>
**Preconditions:** must have a job’s post
# Chapter 3
## 3.1 Functional Requirements
We decided to go with the latest technologies to develop this application to give users a better experience. <br>
### 3.1.1 Front-end
For the front end, we will be using HTML, CSS, JavaScript, Bootstrap. This enables cross-platform development, which allows the web app to be compatible with both PC and mobile platforms.
### 3.1.2  Back-end
PHP will be used as the website’s backend. It is very simple and easy to use compared to other scriptinglanguages. It is faster than other scripting languages, e.g., asp and jsp.PHP code will be run on every platform,Linux, Unix, Mac OS X, Windows.PHP provides access logging by creating the summary of recent accesses for the user.
### 3.1.3 User Story

* As a User,<br>
I want to hire Driver so that, I can get desire service from him.<br>
**Confirmation:**<br>
a. User has put his/her name, age, location, NID number/Birth Certificate number, contact number, email into book his/ her desire person.<br>
b. User can view the list of maid which has available for hiring.<br>
c. User can get notify to find their location.<br>
d. User will get a pop up for Driver service.<br>

* As a User,<br>
I want to get Driver job so that, I can give desire service to my clients.<br>
**Confirmation:** <br>
a. User has put his/her name, age, location, NID number/Birth Certificate number, contact number, email idto book his/ her desire person.<br>
b. User can get notify to find their job’s location.<br>
c. Maid can also view the post which he/she also looking for.<br>
d. Maid will get a pop up for Driver service.<br>


* As a User,<br>
I want to hire Maid so that, I can get desire service from him.<br>
**Confirmation:**<br>
a. User has put his/her name, age, location, NID number/Birth Certificate number, contact number, email into book his/ her desire person.<br>
b. User can view the list of maid which has available for hiring.<br>
c. User can get notify to find their location.<br>
d. User will get a pop up for maid service.

* As a User,<br>
I want to get maid job so that, I can give desire service to my clients.<br>
**Confirmation:** <br>
a. User has put his/her name, age, location, NID number/Birth Certificate number, contact number, email idto book his/ her desire person.<br>
b. User can get notify to find their job’s location.<br>
c. Maid can also view the post which he/she also looking for.<br>
d. Maid will get a pop up for maid service.


## 3.2  Non Functional Requirements
### 3.2.1  Performance
It will give the user as quick as the CPU’s performance.This website will so lite and develop with basic features according to user so it’ll take very short time to response.
### 3.2.2  Capacity
We’ll store a lot of maids, drivers and users information along with a secure database so that any user can find their desire job.
### 3.2.3  Service Ability
Users can get full time service from another because of viewing their desired maid/driver’s feedback which willbe given from others.
### 3.2.4  Error Handling
OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.
### 3.2.5  Safety Requirements:
System use must not cause any harm to human users.

# Appendix A

## Glossary

**SRS:** <br>
A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. 

**NID:**  <br>
The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.

**Birth Certificate:**<br>
According to article 7 of United nation convention on the right of child “Every child has the right to a name,birth registration and nationality. As far as possible every child has the right to know and be cared for byhis/her parents”. Birth registration certificate is the first official document for a person. On 2 July of 1873British government promulgated a law to undivided Bengal regarding birth registration.

# 3.4  References
* "HTML5 – Hypertext Markup Language – 5.0". Internet Engineering Task Force. 28 October 2014. Archivedfrom the original on October 28, 2014. Retrieved November 25, 2014. This document recommends HTML 5.0after completion.
* Berners-Lee, Tim (October 29, 1991). "First mention of HTML Tags on the www-talk mailing list". w3.World Wide Web Consortium. Archived from the original on May 24, 2007. Retrieved April 8, 2007.
* "CSS developer guide". Mozilla Developer Network. Archived from the original on 2015-09-25. Retrieved2015-09-24.
* "Instruction separation". The PHP Group. Retrieved 2008-03-16.
* https://www.json.org/json-en.html
* https://www.php.net
* https://www.w3schools.com/default.asp
* https://www.w3schools.com/css/https://reqtest.com/requirements-blog/functional-vs-non-functional-requirements