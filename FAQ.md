> **How can I get started?**

First of all, you'll have to create some questions and answers on the database tables with the same name, remember that you can find the **license** field on **Constants** file, which for the application would be **0**. After you have all the questions and their answers filled, just join the server and register a new account to start the application process.

***


> **How can I make myself admin?**

You'll have to set this manually into your database, under **users** table, there's a field called **adminRank** will should be set to **4**. Remember that you must be offline so the changes have effect.

***


> **The driving school's menu doesn't show up, what's wrong?**

Fill the **questions** and **answers** tables on the database, there should be minimum 3 questions for each test type in order to work.

***


> **How can I create the vehicles required for a job or faction?**

Create them ingame with the **/vehicle** command. After that you'll need to set their faction with the job/faction ids, located under **Constants.cs** file, knowing that if it's a job vehicle, its faction id should be 100 + the job's id.

***

> **There's an error on the console saying that my database does not support SSL connections, what can I do?**

Change the ssl setting on **meta.xml** file.

***

> **There's an exception on the database connection saying that host is not allowed to connect to this MySQL server, how can I fix this?**

First of all, check that you can connect to the MySQL server from another application. If it works, check that your MySQL server's version matches **8.0** or just get the Nugget and libraries corresponding to your MySQL version.

***

> **Is there any kind of command list?**

You can find all the commands available on **Commands.cs** class, those starting with **COM_** prefix on the bottom of the file. You can search for those commands constants on the code if you want more information on how to use them.