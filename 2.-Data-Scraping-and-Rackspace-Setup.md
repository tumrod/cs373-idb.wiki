***
## Data Scraping

From a Star Wars [wikia](http://starwars.wikia.com/wiki/Main_Page) page, we used BeautifulSoup to scrape and store the desired data as a json dictionary. By passing a parameter into the script below, we were able to scrape details and data pertaining to the keyword specific to characters, planets or species. Once the key word is passed in, it will be appended to the root URL of starwars.wikia.com. Initially, it scrapes the content which is then stored as our description, and afterwards scrapes the image URL. However, we cannot be sure whether the image URL is valid for that specific character/species/planet. Therefore, we either have to redefine our algorithm to catch the image error, or do quality control on the images. Lastly, the script will scrape the infobox to fill in the attributes we have for our different models.

```
def get_general(keyword):
	root = "http://starwars.wikia.com/wiki/"
	url = root + keyword
	r  = requests.get(url)

	data = r.text

	soup = BeautifulSoup(data)

	info = {}
	for i in soup.find_all({ "meta" : "content" }, {"property":"og:description"}) :
		info["description"] = i["content"]
	for i in soup.find_all({ "meta" : "content" }, {"property":"og:image"}) :
		info["image"] = i["content"]

	index_i = 0
	for i in soup.find_all("td", { "class" : "infoboxlabel" }) :
		index_j=0
		key = i.get_text().strip()
		for j in soup.find_all("td", { "class": "infoboxcell"}):
			if(index_i == index_j):
				val = j.get_text().strip()
				val = re.sub('\[.*?\]','',val, flags=re.DOTALL)
				val = re.sub('\(.*?\)','',val, flags=re.DOTALL)
				info[key] = val
			index_j += 1
		index_i +=1

	return info
```

The following is an example for scraping planet data. We stored the planet's name in a list, and for each individual planet, we called get_general(keyword) to get the info_dictionary. The planet's name and info_dictionary then act as a key-value pair in all_planets. Afterwards, we write the dictionary as a json file. Our data are stored in [IntergalacticDB/db/](https://github.com/tumrod/cs373-idb/blob/master/IntergalacticDB/db/).

```
    planets = [# a list of the planets that we scraped from the list_of_* page in wikia]
	all_planets = {}
	for i in planets:
		all_planets[str(i)] = get_general(i)
	k = json.dumps(all_planets, sort_keys=True, indent=4)
	write_dict_json(k, "planets")
```

## Setup Rackspace
After we obtained Rackspace account and set up the server by following this [guide](rack.to/utaustin) from Everett Toews. We used gunicorn and nginx to deploy the IntergalacticDB. We took several steps from this [tutorial](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/) to help us with the configurations.

###Requirements:
* nginx/1.4.6 (Ubuntu)
* gunicorn 19.3.0
* Python 3.4.0
* Flask 0.10.1
* pip
* virtualenv 13.1.0
* Supervisor 3.0b2
* requests 2.2.1
* Flask-SQLAlchemy 2.0
* SQLAlchemy 1.0.6
* psycopg2 2.4.5
* postgresql 9.3.9

###Nginx Configuration:

* Start nginx and reconfigure nginx sites-enabled
```
# starting nginx
$ sudo /etc/init.d/nginx start

# remove the default and setup our own configuration
$ sudo rm /etc/nginx/sites-enabled/default
$ sudo touch /etc/nginx/sites-available/<project_name>
$ sudo ln -s /etc/nginx/sites-available/<project_name> /etc/nginx/sites-enabled/<project_name>
```

* Edit the configuration
```
$ sudo vi /etc/nginx/sites-enabled/<project_name>
```
Add the following configuration to the /etc/nginx/sites-enabled/<project_name>.conf file

```
server {
    listen <domain name/or ip address>:80;
    include /etc/nginx/mime.types;
    server_name <domain name>;

    location / {
        proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        if (!-f $request_filename) {
            proxy_pass <ip address>:8000;
            break;
        }
    }
}
```

Nginx will originally be setup at port 80, which is the usual port when the domain name redirected to ip address. We then forwarded to port 8000 when running gunicorn.

This image from [the tutorial](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/) explains the process nicely.

![](https://raw.githubusercontent.com/realpython/flask-deploy/master/images/localhost2.jpg)

* Setup supervisorctl for gunicorn deployment
```
$ vi /etc/supervisor/conf.d/<project_name>.conf

# inside the file
[program:<project_name_to_be_called>]
command = gunicorn <main_running_file(it should has app.run() in the file)>:app -b <ip_address>:8000
directory = <location_of_main_running_file>
user = <user>
```

* Starting gunicorn with supervisorctl
```
$ sudo pkill gunicorn
$ supervisorctl reread
$ supervisorctl update
$ supervisorctl restart <project_name_to_be_called>
```