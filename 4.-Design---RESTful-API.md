##RESTful API

Apiary allows you to create and share your API Design within minutes.    
By using the in-site and collaborative API Blueprint Editor, a mock up can be generated, documented and pushed to your github repo. Two clicks will link Apiary to a repository of your choice. With every update to the API, Apiary automatically commits to the designated repo, allowing for quick and easy collaboration, debugging, and documentation. 

####Apiary Features
With "Apiary for Teams", developers, testers, architects, product managers, clients, and partners can all collaborate effectively and provide unique perspectives to the design of your APIs. The six main features that allow for this include:  
1. Dashboard - A dedicated, web-based team and API blueprint management dashboard.  
2. Access Control - Role-based access control over API documents.    
3. Roles - Admin, Editor, and Viewer roles.  
4. Provisioning - Add and remove team members from API design projects.  
5. Template - Shared API blueprint templates to bootstrap new projects.   
6. Customization - Default settings for API blueprint visibility and new team member provisioning.

####Setting up Apiary
Go to <www.apiary.io> and sign in with your GitHub account, or sign up with your e-mail.

Link to our Apiary: [http://docs.starhub.apiary.io](http://docs.starhub.apiary.io)

###API Endpoints
All the endpoints within the API return data in JSON format.

####/api/characters  
Returns an array containing individual characters and their details.  
####/api/characters/:name
Returns a single Star Wars character with the id equal to ":name".  
####/api/species
Returns an array containing species and their details.  
####/api/species/:name  
Returns a single Star Wars species with the id equal to ":name".  
####/api/planets
Returns an array containing individual planets and their details.
####/api/planets/:name
Returns a single Star Wars species with the id equal to ":name".

***

##DB Models
###Characters:
##### /api/characters
By calling ```GET``` on characters, a list of all the characters in the data base will be returned, along with their individual details as a JSON dictionary, separated by commas. Each character has a species attribute, connecting the character to species, along with a planet attribute, which represents the planet that they inhabit. This attribute provides a link from character to planet.  
####Character:
##### /api/characters/{name}
Every Character has its own individual name, different from all other characters. Knowing this, the name of the character is a unique identifier to all characters, and allows for ```/api/characters/{name}``` to retrieve a particular character based on its name as a JSON object.
######Attributes:
```
name
planet
species
birth
gender
height
description
image
```

###Species:
#####/api/species
A ```GET``` call on species will return a list of all the species in the Star Wars database in a JSON object. Each species will have a list of characters that are a part of that particular species, providing a connection from species to characters. In addition, a list of planets is also provided, representing which planets the individual species occupies, and yielding a relationship between species and planets. 

####Species:
#####/api/species/{name}
No two species share a name, making a species' name unique and available to act as an ID in order to retrieve information on a specific species. ```/api/species/{name}``` will return a JSON object containing one species equaling the ```{name}``` sent in.
######Attributes:
```
name
characters
planets
language
classification
description
image
```

###Planets:
#####/api/planets
Calling ```GET``` on planets will return a list of all the planets in the database along with each planet's attributes in a JSON object. Each planet will have a list of characters that inhabit that particular planet, establishing a relationship between planet and character. In addition, a list of species will also be provided to represent the kinds of species populating the planet and thus linking planets to species. 
####Planet:
#####/api/planets/{name}
Each planet contains a different name, allowing for ```{name}``` to be a key to find details on a particular planet. /api/planets/{name} will return a JSON object containing the planet where the name matches the name of the planet.
######Attributes:
```
name
characters
species
region
system
description
image
```

***

##Models

Our models are designed to represent our core data objects, Characters, Planets and Species. We defined these models in a model class by the same name, which then SQLAlchemy uses to instantiate them using the technique known as Object-relational mapping which will be discussed further in detail a little later. These models have the capability of being instantiated, providing access to static methods for data retrieval and instance getter methods which are used by Jinja in the template rendering phase. In phase I of our project, we had files with static data pretend to be our database. 

In phase II of the project, we have a Postgres database that communicates with our application through SQLAlchemy, which is a Python SQL Toolkit and Object Relational Mapper. It provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language. We use SQLAlchemy mainly because of its object-relational mapper (ORM) functionality, which provides a data mapper pattern, where classes can be mapped to the database in open ended, multiple ways - allowing the object model and database schema to develop in a cleanly decoupled way from the beginning.

These models have the capability of sorting data on any given model attribute in two ways, ascending and descending. The way the models are sorted is always by ascending order. We used a javascript sorting library that takes care of all the sorting features in the front end, so there is no need to make a request to the app in order to sort. 

It is important to remember that we are pulling data from the database each time the app starts, meaning that we have a model in our hands from which to read values from. What we do then is pass each model entry into the appropriate template to be rendered which then goes through the Jinja template engine and in turn renders the HTML. All of this HTML is dynamically rendered based on the request.


***

## Routing Design
###Flask for Website Rendering
In order to use Flask, we first imported Flask and the `render_template` from the Flask module. Next, we instantiated ```app``` to be a new Flask object so that we could use it to redirect the route to a certain `render_template(page.html)` we designed. Here is an example of our routing to certain HTML page.

```
app = Flask(__name__)

@app.route('/about')
def about():
    return render_template('about.html')

if __name__ == '__main__':
    app.run()
```

The above example defines a route from root to the about page. `app.route()` defines the path and `render_template('about.html')` calls the HTML file we created.

Since there are 3 models for our web application, we created different routes for each of the models. We have `/characters`, `/planets`, and `/species`. In addition with the model route, we also have a route for individual object, which will be called by `/characters/<character>`. Furthermore, we have conditional route for the model according to `sort_by` value. Here is the example of route defining for characters model.

```
@app.route('/characters')
@app.route('/characters/<character>')
def characters(character=None):

    if character is not None:
        return render_template('character.html', character=Character.get(character))
    else:
        all_characters = Character.get_all()

    return render_template('characters.html', all_characters=all_characters)
```

The characters() function is redirecting to different HTML pages according to the parameter passing in. If we passed in a specific character's name, the first condition will be True; therefore, the page gets redirected to `'/characters/<character>'`, which rendered `character.html` for each individual character object.

Finally, if nothing was passing in as a parameter, the page gets redirected to `'/characters'`, which rendered `characters.html` that has all characters in a table format but not sorted in any direction.

The routing for planet and species also work the same way as character's routing.