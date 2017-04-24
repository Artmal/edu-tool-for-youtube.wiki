Open MySQL Workbench and on the home page(on section MySQL Connections) choose Local Instance MySQL57. Connection need to have the following properties:
* Username: root
* Password: root

Login with with given username and password.

Now you need set up environment for executing queries. Press CTRL + T. It will open new Query Tab. 

Then you need to create database for the project. You need to execute the following query: 
`CREATE DATABASE edu_tool_for_youtube;`

Now switch to the database:
`USE edu_tool_for_youtube;`

Execute all queries from [database.sql](https://github.com/Artmal/edu-tool-for-youtube/blob/master/src/main/resources/database.sql) in order to create skeleton for the database.