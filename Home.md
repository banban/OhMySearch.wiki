### Welcome to "Oh My Search" wiki!
This abstract describes some goals of the project.

First of all, it is example of end to end solution for specific problem in specific scope. 
The problem is how to find valuable info in the heap of (un)structured in fast, secure and reliable manner with minimum resources and efforts.

The scope is typical corporate windows environment with common resources: shared files with predefined extension (pdf, MS Office documents and emails, images, etc.), Active Directory domain security, SQL Server databases, etc. 

Also, solution should be free of charge (or low cost). The main architectural factors are: 
* Containerisation. All modules are isolated and independent with
* Customizable API and powerful front ends 
* Simple and scalable with clustering; easy to maintain and monitor
* Open source and reliable search engine with reach API

In general, solution contains 2 parts:
* Back end. Elastic Search v5 was chosen as search engine for the solution. PowerShell scripts and ElasticSearch configurations were set up as examples for integration, automation and monitoring.
* Front end. ASP.Net Core was chosen as best fitted for that kind of tasks. It covers all typical front end requirements

The key concept of isolation is environment. It allows to run dev, test and prod separately without crossing boundaries and changing code. Front/Back end executables and scripts read variables from environment. In current context **Environment - is Windows user profile**. Which means you can have only 1 environment per user profile.

Please follow [Preperations](/banban/OhMySearch/wiki/Preperations) instructions.