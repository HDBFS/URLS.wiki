
 Short Note On Entity Framework And Linq
1)What is Entity?
Entity: An entity represents a single instance of your domain object saved into the database as a record. It has some attributes that we represent as columns in our tables.
Each Entity is generated from its corresponding class and we can add attributes to entity which are used for performing operations using linq.
2)What is Entity Framework?
Official Definition: “Entity Framework is an object-relational mapper (O/RM) that enables .NET developers to work with a database using .NET objects. It eliminates the need for most of the data-access code that developers usually need to write.”
3)Use of Entity Framework over ADO.NET
Prior to .NET 3.5, we (developers) often used to write ADO.NET code or Enterprise Data Access Block to save or retrieve application data from the underlying database. We used to open a connection to the database, create a DataSet to fetch or submit the data to the database, convert data from the DataSet to .NET objects or vice-versa to apply business rules. This was a cumbersome and error prone process. Microsoft has provided a framework called "Entity Framework" to automate all these database related activities for your application.
Entity Framework is an open-source ORM framework for .NET applications supported by Microsoft. It enables developers to work with data using objects of domain specific classes without focusing on the underlying database tables and columns where this data is stored. With the Entity Framework, developers can work at a higher level of abstraction when they deal with data, and can create and maintain data-oriented applications with less code compared with traditional applications.
4)Features Of Entity Framework
Cross-platform: EF Core is a cross-platform framework which can run on Windows, Linux and Mac.
Modelling: EF (Entity Framework) creates an EDM (Entity Data Model) based on POCO (Plain Old CLR Object) entities with get/set properties of different data types. It uses this model when querying or saving entity data to the underlying database.
Querying: EF allows us to use LINQ queries (C#/VB.NET) to retrieve data from the underlying database. The database provider will translate this LINQ queries to the database-specific query language (e.g. SQL for a relational database). EF also allows us to execute raw SQL queries directly to the database.
Change Tracking: EF keeps track of changes occurred to instances of your entities (Property values) which need to be submitted to the database.
Saving: EF executes INSERT, UPDATE, and DELETE commands to the database based on the changes occurred to your entities when you call the SaveChanges() method. EF also provides the asynchronous SaveChangesAsync() method.
Concurrency: EF uses Optimistic Concurrency by default to protect overwriting changes made by another user since data was fetched from the database.
Transactions: EF performs automatic transaction management while querying or saving data. It also provides options to customize transaction management.
Caching: EF includes first level of caching out of the box. So, repeated querying will return data from the cache instead of hitting the database.
Built-in Conventions: EF follows conventions over the configuration programming pattern, and includes a set of default rules which automatically configure the EF model.
Configurations: EF allows us to configure the EF model by using data annotation attributes or Fluent API to override default conventions.
Migrations: EF provides a set of migration commands that can be executed on the NuGet Package Manager Console or the Command Line Interface to create or manage underlying database Schema.
5)Architecture of Entity Framework:

 
As per the above figure, Entity Framework fits between the business entities (domain classes) and the database. It saves data stored in the properties of business entities and also retrieves data from the database and converts it to business entities objects automatically.

Entity Framework Latest Versions:
Microsoft introduced Entity Framework in 2008 with .NET Framework 3.5. Since then, it released many versions of Entity Framework. Currently, there are two latest versions of Entity Framework: EF 6 and EF Core. The following table lists important difference between EF 6 and EF Core.
 
EF6 Version History:
EF Version	    Release Year	                      .NET Framework
EF 6	                      2013	                             .NET 4.0 & .NET 4.5, VS 2012
EF 5	                      2012	                             .NET 4.0, VS 2012
EF 4.3	                      2011	                             .NET 4.0, VS 2012
EF 4.0	                      2010	                             .NET 4.0, VS 2010
EF 1.0 (or 3.5)        2008	                            .NET 3.5 SP1, VS 2008
EF Core Version History:
EF Core Version              Release Date	                      .NET Framework
EF Core 2.0	                        August 2017	         . NET Core 2.0, VS 2017
EF Core 1.1	                   November 2016                     .NET Core 1.1
EF Core 1.0	                         June 2016	                        .NET Core 1.0
How Entity Framework Works?
Entity Framework API (EF6 & EF Core) includes the ability to map domain (entity) classes to the database schema, translate & execute LINQ queries to SQL, track changes occurred on entities during their lifetime, and save changes to the database.
 
Entity Framework Architecture:

 

The following figure shows the overall architecture of the Entity Framework.
Let's look at the components of the architecture individually.
EDM (Entity Data Model): EDM consists of three main parts - Conceptual model, Mapping and Storage model.
Conceptual Model: The conceptual model contains the model classes and their relationships. This will be independent from your database table design.
Storage Model: The storage model is the database design model which includes tables, views, stored procedures, and their relationships and keys.
Mapping: Mapping consists of information about how the conceptual model is mapped to the storage model.
LINQ to Entities: LINQ-to-Entities (L2E) is a query language used to write queries against the object model. It returns entities, which are defined in the conceptual model. You can use your LINQ skills here.
Entity SQL: Entity SQL is another query language (For EF 6 only) just like LINQ to Entities. However, it is a little more difficult than L2E and the developer will have to learn it separately.
Object Service: Object service is a main entry point for accessing data from the database and returning it back. Object service is responsible for materialization, which is the process of converting data returned from an entity client data provider (next layer) to an entity object structure.
Entity Client Data Provider: The main responsibility of this layer is to convert LINQ-to-Entities or Entity SQL queries into a SQL query which is understood by the underlying database. It communicates with the ADO.Net data provider which in turn sends or retrieves data from the database.
ADO.Net Data Provider: This layer communicates with the database using standard ADO.Net.
                                                                            LINQ
What is Linq?
LINQ (Language Integrated Query) is a Microsoft programming model and methodology that essentially adds formal query capabilities into Microsoft .NET-based programming languages. LINQ offers a compact, expressive, and intelligible syntax for manipulating data. The real value of LINQ comes from its ability to apply the same query to an SQL database, a DataSet, an array of objects in memory and to many other types of data as well. LINQ requires the presence of specific language extensions.
Advantages of Linq:
Familiar language: Developers don’t have to learn a new query language for each type of data source or data format.
Less coding: It reduces the amount of code to be written as compared with a more traditional approach.
Readable code: LINQ makes the code more readable so other developers can easily understand and maintain it.
Standardized way of querying multiple data sources: The same LINQ syntax can be used to query multiple data sources.
Compile time safety of queries: It provides type checking of objects at compile time.
IntelliSense Support: LINQ provides IntelliSense for generic collections.
Shaping data: You can retrieve data in different shapes.
sample Linq Queries:
Example 1:
In a LINQ query, the first step is to specify the data source. In C# as in most programming languages a variable must be declared before it can be used. In a LINQ query, the from clause comes first in order to introduce the data source (customers) and the range variable (cust).
var queryAllCustomers = from cust in customers
                        select cust;
The range variable is like the iteration variable in a foreach loop except that no actual iteration occurs in a query expression. When the query is executed, the range variable will serve as a reference to each successive element in customers. Because the compiler can infer the type of cust, you do not have to specify it explicitly.
Example2:
Filtering:
Probably the most common query operation is to apply a filter in the form of a Boolean expression. The filter causes the query to return only those elements for which the expression is true. The result is produced by using the where clause. The filter in effect specifies which elements to exclude from the source sequence. In the following example, only those customers who have an address in London are returned.
var queryLondonCustomers = from cust in customers
                           where cust.City == "London"
                           select cust;
You can use the familiar C# logical AND and OR operators to apply as many filter expressions as necessary in the where clause. For example, to return only customers from "London" AND whose name is "Devon" you would write the following code:
where cust.City=="London" && cust.Name == "Devon"
To return customers from London or Paris, you would write the following code:
where cust.City == "London" || cust.City == "Paris"
Example 3:
Ordering:
Often it is convenient to sort the returned data. The orderby clause will cause the elements in the returned sequence to be sorted according to the default comparer for the type being sorted. For example, the following query can be extended to sort the results based on the Name property. Because Name is a string, the default comparer performs an alphabetical sort from A to Z.
var queryLondonCustomers3 = 
                                      from cust in customers
                                     where cust.City == "London"
                                  orderby cust.Name ascending
                                        select cust;
To order the results in reverse order, from Z to A, use the orderby…descending clause.
Example 4:
Grouping:
The group clause enables you to group your results based on a key that you specify. For example you could specify that the results should be grouped by the City so that all customers from London or Paris are in individual groups. In this case, cust.City is the key.
 var queryCustomersByCity =
                                        from cust in customers
                                         group cust by cust.City;
Example 5:
Joining:
Join operations create associations between sequences that are not explicitly modeled in the data sources. For example you can perform a join to find all the customers and distributors who have the same location. In LINQ the join clause always works against object collections instead of database tables directly.
var innerJoinQuery =
                                        from cust in customers
                                   join dist in distributors on cust.City equals dist.City
 select new { CustomerName = cust.Name, DistributorName = dist.Name };
In LINQ you do not have to use join as often as you do in SQL because foreign keys in LINQ are represented in the object model as properties that hold a collection of items. For example, a Customer object contains a collection of Order objects. Rather than performing a join, you access the orders by using dot notation:
from order in Customer.Orders...
Example 6:
Count():
we can get the count of records in two ways
1)var purchCount = (from purchase in myBlaContext.purchases select purchase).Count();
2)var purchCount = myBlaContext.purchases.Count()
Difference between Single(), SingleOrDefault(), First() and FirstOrDefault() in Linq:
First():
When we Use First() in LINQ in Query Syntax Or Method Syntax, At that Time If we Do not Get any Record Corresponding To Expression in Where Clause then It Will Throw You Exception as: InvalidOperationException: Sequence contains no elements.
ID	Name	    Year         Addres     Income	          UserName
1	PQR	2010-2011	 C	       50000	             S123
2	PQR	2012-2013	 C	      180000	            S123
3	XYZ	2013-2014	 B	      200000	            S789
4	ABC	2013-2014	 A	       350000	             S253
Var x=(from m in Member  
Where m.UserName=’S000’  
Select m.Name,m.Income,m.Year ).First()  
In The Member table There Is no Such Record Which Will Match the expression so Above Query will Throw: InvalidOperationException: Sequence contains no elements.
When There Are Multiple Records Releted To TO Matching Expression and If You want only the First One Then You can Use First().
i.e: 
Var x=(from m in Member  
Where m.UserName=’s123’  
Select m.Name,m.Income,m.Year).First()  
Then You Will get The Result Like:
PQR	2010-11	50000	     S123
FirstOrDefault():
When we Use FirstORDefault () in LINQ in Query Syntax Or Method Syntax, At that Time If we Do not Get any Record Corresponding To Criteria in Where Clause then It Will return Some Default Value (Null).
Var x=(from m in Member  
Where m.UserName=’S000’  
Select m.Name,m.Income,m.Year ).FirstOrDefault()  
In The Member table There Is no Such Record Which Will Match the expression so Above Query will Return Default value as Null but Not An Exception.
Var x=(from m in Member  
Where m.UserName=’S123’  
Select m.Name,m.Income,m.Year ).FirstOrDefault()  
Then You Will get The Result Like:
PQR	2010-11	50000	           S123
⦁	FirstOrDefault () returns First Element Of Sequence.
⦁	FirstOrDefault () does not throws Exception when There IS No element Present in Table.
Single:
It returns a single specific element from a collection of elements if element match found. An exception is thrown, if none or more than one match found for that element in the collection.
SingleOrDefault:
It returns a single specific element from a collection of elements if element match found. An exception is thrown, if more than one match found for that element in the collection. A default value is returned, if no match is found for that element in the collection.
Console.WriteLine(data.SingleOrDefault(d => d >= 100));
Query Expression Syntax :
from [identifier] 
in [source collection]
let [expression]
where [boolean expression]
order by [expression(ascending/descending)]
select [expression]
group [expression] by [expression] 
into [expression]



