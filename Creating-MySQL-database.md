Open MySQL Workbench and on the home page(on section MySQL Connections) choose Local Instance MySQL57. Connection need to have the following properties:
* Username: root
* Password: root

Login with with given username and password.


***
If you don't have the connection, you need to create it. Connection properties should be same as on the screenshot below:
![](https://3.downloader.disk.yandex.ua/disk/1328e022abb0b41405914a87a8262cc34a947cbceed6ef7d1c73e237f34a3730/58fdc479/Me2cSRQnbrpvy9C-NizggcWjKIiUGKkv3rCYcTqlwW_vMXAE0aRyTtswDnTtFNM59BlJRIsDF_YXGQ9kCWOK1g%3D%3D?uid=0&filename=Screenshot%202017-04-24%2008.24.16.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=26497&hid=b4f1f7ebee32a763e7fe7446e335c82d&media_type=image&tknv=v2&etag=a7378c9b2ae4a41ad31547c902148ea2)
***



Now you need to set up environment for executing queries. Press CTRL + T. It will open new Query Tab:
![](https://2.downloader.disk.yandex.ua/disk/e07fa678b476cbfc758ec81e87b82075c12d64ac1a022536e670aba04c3e00b8/58fdc515/Me2cSRQnbrpvy9C-NizggSes0TbJGhmgnqqXwrkoDopKoybATljb9wWIishPxFdbrm9mCATuPBtTv8INvXauFw%3D%3D?uid=0&filename=Screenshot%202017-04-24%2008.26.50.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=48663&hid=22e6f6044369b3999ca8a80f74fcc18a&media_type=image&tknv=v2&etag=4ecb6beb12595dfefabe91474fe1e6e0)

Then you need to create database for the project. You need to execute the following query: 
`CREATE DATABASE edu_tool_for_youtube;`

Now switch to the database:
`USE edu_tool_for_youtube;`

Execute all queries from [database.sql](https://github.com/Artmal/edu-tool-for-youtube/blob/master/src/main/resources/database.sql) in order to create skeleton for the database.