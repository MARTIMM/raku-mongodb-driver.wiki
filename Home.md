# Welcome to the Mongo Perl6 driver wiki!

This set of modules will (hopefully) provide access to a mongodb database server. What is important here is that the code is written to talk against servers of which the version is higher than 3.\*. There are many changes compared to version 2.\* that I decided to go for the newest bloke in town because Perl 6 also is.

Perl 6 is still not out but will perhaps this year(2015). In the mean time things are still changing and because of that this code might need to change too. Keep your implementation up to date. That is, the modules are tested against Rakudo Perl using moarvm.

MongoDB is also depending on the BSON package beside others. This package is responsible for (de)serializing documents transported to and from the server.

# Big changes

After getting some insight provided by A.Jesse Jiryu Davis and David Golden big changes are necessary. 
* In BSON a module is made called BSON::Document which will become the main vehicle to store documents and commands whithout loosing input order like a Hash does.
* Slash out many helper functions and show how to do it yourself using the information from the MongoDB document reference.
* Because of the above much of the wire protocol can be removed.

It follows that many of the things mentioned below will become different then.

## What is accomplished until now

* Simple CRUD operations. While these functions are in place it should be tested more fully to see if all mongo commands are understood. Examples like use of $gt in searches and updates.
* Methods are added to get some information about the CRUD operations like counting and skipping records
* Additional operations are added to control databases, collections and indexes such as create and drop. Indexes are used to speed up CRUD operations. Methods to get information about the database and collection are also implemented. Examples are version, build_info and list_collections.
* Testing is now using a sand-boxed mongo server leaving any existing running database in peace. The disadvantage of this approach is that testing takes a lot more time because when mongod starts for the first time, it needs to initialize its environment by creating some files taking up several gigabytes besides a lot of other files like the pid file and lock files. There are also advantages like no accidental messing up user data and testing several mongodb facilities like authentication, replication and sharding. It is also possible to setup more interesting test cases with other databases and collections and references between them.
* Methods to create accounts. Now that the mongo server is sand-boxed the authentication can also be tested. This is still a todo, see below.

## Things to do

* Authentication must be tested now that accounting is in place. Also methods to control roles must be implemented.
* There are lots of mongo methods still to be written, see the README in [MARTIMM/mongo-perl6-driver](https://github.com/MARTIMM/mongo-perl6-driver).
* Try to speed up things.
* More documentation.
* Testing more of MapReduce and other JavaScript things

## More things to do but not on a very high priority

* Replication is a next step. Method and test needs to be written. Mongo server test setup might prove to be a more difficult task.
* Sharding is also something to think about. 
