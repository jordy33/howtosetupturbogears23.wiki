Create a Turbo Gears Project

Create an environment, will name the environment project1env:
```
mkvirtualenv --no-site-packages project1env
```
Install Turbo Gears Framework and tools:
```
pip install turbogears2 tg.devtools
```
Create an empty project:

```
gearbox quickstart -s -n -m project1
```

The quickstart command creates the Turbogears project also the command provides a bunch of options 
to choose which template engine to use, which database engine to use various other options:
  
optional arguments:  
  -a, --auth            add authentication and authorization support . 
  -n, --noauth          No authorization support . 
  -m, --mako            default templates mako . 
  -j, --jinja           default templates jinja . 
  -k, --kajiki          default templates kajiki . 
  -g, --geo             add GIS support . 
  -p PACKAGE, --package PACKAGE . 
                        package name for the code . 
  -s, --sqlalchemy      use SQLAlchemy as ORM . 
  -i, --ming            use Ming as ORM . 
  -x, --nosa            No SQLAlchemy . 
  --disable-migrations  disable sqlalchemy-migrate model migrations . 
  --enable-tw1          use toscawidgets 1.x in place of 2.x version . 
  --skip-tw             Disables ToscaWidgets . 
  --skip-genshi         Disables Genshi default template . 
  --minimal-quickstart  Throw away example boilerplate from quickstart project . 
  
```
gearbox quickstart -s -n -m project1
```