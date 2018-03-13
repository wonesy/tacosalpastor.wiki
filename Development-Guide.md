# Development Guide

## Directory Layout

```bash
$ tree -d    
.
└── alpastor      ………………… This is the top-level directory
    ├── alpastor  ………………… This contains project-wide settings
    │ 
    ├── epita     ………………… This is where almost all of our work goes
    │
    ├── static    ………………… Contains static files such as...
    │   ├── css   ………………… ... CSS 
    │   └── js    ………………… ... Javascript
    └── templates ………………… ... HTML templates
```

## Activate virtual environment

You must activate the virtual environment to work from within it.

### Source the environment setup file
```bash
# Activate virtual environment from git repository location
cd ~/path/to/tacosalpastor
# then source the file
source venv/bin/activate
```

## Adding a new web page

Adding a new webpage is a two step process:

### Create a new view
```python
# Add this to epita/views.py
def newView(request):
    return HttpResponse("This will show on new page")
```

### Indicate URL to access view
```python
# add new URL to this structure in alpastor/urls.py
urlpatterns = [
    path('', views.home, name='home'),
    path('newview/', views.newView, name='newview'),
    path('people/', views.people, name='people'),
    path('admin/', admin.site.urls),
]
```

Now people will be able to see this when they access <servername>/newview

## Adding a new database table

Django uses a structure called Models that abstracts away the database, including even SQL queries. To add a new table, add a new class that inherits from models.Model

### Add a new model

```python
# Add this to epita/models.py
class NewTable(models.Model):
    integer_field = models.IntegerField()
    string_field = models.CharField(max_length=100)
    boolean_field = models.BooleanField()
    fk_field = models.ForeignKey(Student, on_delete=models.CASCADE) # FK to Student table
```

### Update database

```bash
python manage.py makemigrations
python manage.py migrate
```