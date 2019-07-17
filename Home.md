# Symfony Dependent Dropdown

## Objective:
How to build a dependent dropdown with entities populated from the database with Doctrine. On a form with two dropdown select menus we want one select to be determined by the selected option of the first. In our example the list of neighborhoods will be determined by the city that is selected. 


***


Building dependent dropdowns in Symfony is a lot more involved than building and populating normal forms. But once you've got the idea it can be done quite quickly and mechanically.

To learn this myself I started with a tutorial that I found here: https://ourcodeworld.com/articles/read/652/how-to-create-a-dependent-select-dependent-dropdown-in-symfony-3 but I couldn't get it to work properly, I also watched and used material from Symfony Casts https://symfonycasts.com/screencast/symfony-forms/choice-type-fields which was pretty good, and is the model that I used, but lacked the entity part. 

If you're comfortable with forms and objects with Symfony and understand the event system, you might like to try the ourcodeworld tutorial first... you might need to make adjustments based on the version of Symfony that you are using.

Actually I found the whole thing pretty confusing at times given my inclincation to make typos, the complexity and number of moving parts and the fact that PHP / Symfony in general isn't super verbose in it's error descriptions. If there are better ways I could have done something I would love to know!

So as remnant of the first attempt I am also using the city / neighborhood model. This tutorial is what I would have liked to have seen in the first instance. I realised that it was going to be more than just copy pasting some code to get it to work.

## Step 1
Set up your Symfony install and set up the Entities. You can either make your own or clone this project. If you use this project don't forget to run:
* composer install
and to set up the database connection properties in .env

I suggest setting up your own entities as it seems to help the concepts gel a little better. In any case you will need three entities. 
* Person
* City
* Neighborhood (dependent on City) 

* Person has a One-To-Many relationship with City.
* City has a One-To-Many relationship with Neighborhood.
