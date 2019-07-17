# Symfony Dependent Dropdown

## Objective:
How to build a dependent dropdown with entities populated from the database with Doctrine. On a form with two dropdown select menus we want one select to be determined by the selected option of the first. In our example the list of neighborhoods will be determined by the city that is selected. 


***


Building dependent dropdowns in Symfony is a lot more involved than building and populating normal forms. But once you've got the idea it can be done quite quickly and mechanically.

To learn this myself I started with a tutorial that I found here: https://ourcodeworld.com/articles/read/652/how-to-create-a-dependent-select-dependent-dropdown-in-symfony-3 but I couldn't get it to work properly, I also watched and used material from Symfony Casts https://symfonycasts.com/screencast/symfony-forms/choice-type-fields which was pretty good, and is the model that I used, but lacked the entity part. 

If you're comfortable with forms and objects with Symfony and understand the event system, you might like to try the ourcodeworld tutorial first... you might need to make adjustments based on the version of Symfony that you are using. If you would like abit more explaining and context read on...

Actually I found the whole thing pretty confusing at times given my inclincation to make typos, the complexity and number of moving parts and the fact that PHP / Symfony in general isn't super verbose in it's error descriptions. If there are better ways I could have done something I would love to know!

So as remnant of the first attempt I am also using the city / neighborhood model. This tutorial is what I would have liked to have seen in the first instance. I realised that it was going to be more than just copy pasting some code to get it to work.

## Install the project
Follow the steps [here](https://symfony.com/download) to download the Symfony installer and to create your project. Get the traditional web application install. Call the project anything you like. Perhaps PeopleCity.

## Start the webserver
`/bin/console server:start`

## Make the Entities
You will need three entities: 
* Person (One-To-Many relationship with City)
* City (One-To-Many relationship with Neighborhood)
* Neighborhood (dependent on City) 

Use the built in command line tool to create the Entities:
`./bin/console make:entity`
#### Person - add the properties 'name' and 'surname':

`
 Class name of the entity to create or update (e.g. OrangeGnome):
 > Person

 created: src/Entity/Person.php
 created: src/Repository/PersonRepository.php
 
 Entity generated! Now let's add some fields!
 You can always add more fields later manually or by re-running this command.

 New property name (press <return> to stop adding fields):
 > name
 Field type (enter ? to see all types) [string]:
 > 
 Field length [255]:
 > 
 Can this field be null in the database (nullable) (yes/no) [no]:
 > 
 updated: src/Entity/Person.php
 Add another property? Enter the property name (or press <return> to stop adding fields):
 > surname 
 Field type (enter ? to see all types) [string]:
 > 
 Field length [255]:
 > 
 Can this field be null in the database (nullable) (yes/no) [no]:
 > 
 updated: src/Entity/Person.php
 Add another property? Enter the property name (or press <return> to stop adding fields):
 > 
`




#### City - add the property 'name'.
#### Neighborhood add the property 'name'.

Now that you have the basic entities set up you can add their relationships. Again use:
`./bin/console make:entity`
This time you can enter in the names of your already existing entities and it will auto-complete. 

For person add a property name of city, then add it as a One-To-Many type, and accept the defaults.
For city add the property of neighborhood and then add the field type as One-To-Many

## Build the forms
Now that you have the entities you can build the forms. Use the build in form generators for ease:

`/bin/console make:crud`

Make them for each of the entities. Take note of the urls that are generated and go and test them by adding some data.

### 



