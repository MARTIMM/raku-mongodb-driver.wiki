# Connecting to a mongo server

Below is a small piece of code showing how to connect to a server, specify a database and a collection to work with followed by adding a document to the collection. The default hostname for the server and its port number is **localhost** and **27017**. Use the properties *:host* and *:port* to set them if different values are needed.
```
use MongoDB;

my MongoDB::Connection $connection .= new();
my MongoDB::Database $database = $connection.database( 'test');
my MongoDB::Collection $collection = $database.collection( 'perl_users');

my Hash $document1 = {
  'name'      => 'PaweÅ Pabian',
  'nick'      => 'bbkr',
  'versions'  => [ 5, 6 ],
  'author'    => {
      'BSON'          => 'https://github.com/bbkr/BSON',
      'Integer::Tiny' => 'http://search.cpan.org/perldoc?Integer%3A%3ATiny',
  },
  'IRC' => True,
};

$collection.insert( :continue_on_error(False), {%document1}, $document2);
```
