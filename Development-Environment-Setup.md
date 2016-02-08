Create the database user

````createuser --superuser lovebank````

Setup the databases

````
psql -U lovebankuser lovebank_development
psql -U lovebankuser lovebank_test
````

Run the database migration tool
````
rake db:migrate RAILS_ENV=test
````
