# The Wikidata Research



* ### What is Wikidata?

   Wikidata is part of the Wikimedia family and it is a sister project of Wikipedia. We can think of Wikidata as like a huge repository of data that anybody can edit, just like Wikipedia. Wikidata can be used to find answers to certain questions such as "what is the number of total castles that are in Turkey?". This example question's answer can be found with research on Wikipedia but it is an exhausting and long process. However, the data in Wikidata is arranged in such a way that both computers and humans can read it easily. This arrangement allows us to query our questions about the world's data. Also, it is worth noting that all the content on Wikidata is published on Creative Common Licenses, therefore anybody can use it for free.



* ### What problems that Wikidata solves?

  There are two main problems that Wikidata seeks to solve. One of that problems is out-of-date data. This problem is apparent in Wikipedia. For example, let's assume that on Istanbul's Turkish and English Wikipedia page the population of Istanbul writes as 17 million today. Also, let's assume that 2 million people left Istanbul because of overpopulation in 2024. The population data of Istanbul's Turkish Wikipedia page was updated to 15 million people but the English Wikipedia page stayed the same. As we can see from this example, out-of-date data is common and causes inconsistency. That is the first problem that Wikidata tries to solve.

  The second problem that Wikidata tries to solve is 'categories and their limitations', let's give an example to explain that. For example, If you want an answer to the question: 'Which countries in the world speak more than one language. Although this information is on Wikipedia in order to find the exact answer to this question you have to search every wiki page of more than 200 countries! However, Wikipedia has categories for solving this problem partly. If someone created 'countries that speak more than one language you can get that data from Wikipedia as well. However, if you add more constraints to your query such as 'Which countries in the world speak more than one language and have a female president?', then it is getting harder to reach the data you want. This is the problem of 'categories and their limitations'. We will discuss what Wikidata does to solve these problems in the following subsection.



* ### What solutions that Wikidata provides?

  Wikidata provides one solution to 2 key problems that are mentioned above. The solution is 'editable central storage for structured and linked data'. Let's divide this definition into packages in order to explain the definition. Let's first start with the 'central storage' part. For example, If we had data about the population size of one place and update it then we would not have to change the data of all the projects separately because they would change as they get data from central storage. 

  Let's continue to examine the solution. 'Structured data' means that each individual piece of data is managed on its own. It is identified and defined on its own. This is distinct from Wikipedia. A computer can identify, isolate and calculate that structured data and this helps us to create queries that we have mentioned above. Structured data is structured as follows: 

  Statement = Item ---> Property ---> Value, Example statement: Central Park Tower ---> height ----> 472,44 m
  Item is any topic. Premier Lig, England, Spanish, Inception etc. Each Item is described by a series of statements.
  Property is a specific single kind of data relevant to that item. For example, the number of speakers of Spanish.
  Value is either a reference to another item ( Earth's highest mountain is Mount Everest ) or a literal value (17.665.323 people).

  Also, each Item and Property have numeric IDs. Item's numeric IDs start with Q and Property's numeric IDs start with P. This has two reasons. First, a name can be used in several concepts. For example, Cambridge(the city), Cambridge(the university), Cambridge(the dictionary). However, with numeric notations, since we have a unique ID for each Item and Property we do not have ambiguity problems. Also, this numeric notation makes Wikidata more computer-readable. 

  Statement example with numeric IDs: 
  Q2631701 -> P2048 -> 472,44

  Q2631701 refers to: https://www.wikidata.org/wiki/Q2631701

  P2048 refers to: https://www.wikidata.org/wiki/Property:P2048

  Wikidata is also a 'linked data' repository. This means that a single piece of data can point at another data. Therefore, for example, If we have a person and if his/her birth location is recorded, this recorded data links to that item such that ( Batuhan's Birth Place: Turkey -> Turkey ).

  This is how Wikidata solves two key problems and works. Thank you!


