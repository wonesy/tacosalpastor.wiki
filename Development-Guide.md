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