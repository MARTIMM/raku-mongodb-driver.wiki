# Welcome to the Mongo Perl6 driver wiki!

This set of modules will (hopefully) provide access to a mongodb database server. What is important here is that the code is written to talk against servers of which the version is higher than 2.6.\*.

This MongoDB driver depends also on the BSON package beside others. This package is responsible for (de)serializing documents transported to and from the server.

# Big changes

After getting some insight provided by A.Jesse Jiryu Davis and David Golden big changes are necessary. 
* In BSON a class is made called BSON::Document which will become the main vehicle to store documents and commands without losing input order like a Hash does.
* Slash out many helper functions and show how to do it yourself using the information from the MongoDB document reference.
* Because of the above much of the wire protocol can be removed. Hence the reason not to support 2.4.*.

It follows that many of the things mentioned below will become different then.

## What is accomplished until now

* Operations which do the most of the operations are methods find() in `MongoDB::Collection` and run-command() in `MongoDB::Database`. The results of find are returned using a `MongoDB::Cursor` object. While these functions are in place it should be tested more fully to see if all mongo commands are understood. Examples of the use of $gt in searches and updates.
* Testing is now using a sandboxed mongo server leaving any existing running database in peace. There are also advantages like no accidental messing up user data and testing several mongodb facilities like authentication, replication, and sharding. It is also possible to setup more interesting test cases with other databases and collections and references between them.
* Tests are split. When installing a simple set of tests are executed while on Travis-CI a larger set is run.
* Methods to create accounts. Now that the mongo server is sandboxed the authentication can also be tested.
* Authentication using SCRAM-SHA1 is implemented.

## Things to do

* Authentication must be tested now that accounting is in place. Also, methods to control user roles could be implemented.
* Try to speed up things.
* More documentation.
* Testing more of MapReduce and other JavaScript things

## More things to do but not on a very high priority

* Sharding is also something to think about. 
