In order to test the application you need to perform the following steps:

#### Prepare the database ####
1. For more details please consult [the Stardog documentation](http://docs.stardog.com/);
2. Create a new database and import the following files in a new database:
 1. The Semantic Clothing Ontology; pick one of the following serialization formats found in [the ontology folder](https://github.com/riquack/semcloth/tree/master/ontology); 
 2. The **dbpedia-triples.ntriples** file from the [dbpedia resource folder](https://github.com/riquack/semcloth/tree/master/dbpedia-resources).
3. Make sure you start the database before using the application.

#### Prepare the application ####
1. Install [the Scala interactive build tool](http://www.scala-sbt.org/);
2. Fetch the repository;
3. Update the **ConnectionPool.scala** file to contain the name of your newly created database;
4. Open a terminal and position yourself in the **restApi** folder and run the following commands:
 1. _sbt_;
 2. _compile_;
 3. _run_.

#### Start using the application ####
1. Open the following URL in a browser: _http://localhost:9000/semcloth/login.html_.