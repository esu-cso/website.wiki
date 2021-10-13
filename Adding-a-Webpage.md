# How to add a webpage
1. Create the html file under templates. Project pages and other sub pages will be in certain folders. Ex: `test.html`

2. Create the views class under _django_project -> views.py_ the views class template_name should have the exact same html file name. Sub pages will be in their own views.py like _projects -> views.py_

```py
class TestPage(TemplateView):
    template_name = 'test.html'
```

3. Create the path for the webpage in _django_project -> urls.py_ then under urlpatterns add the path using the same exact name you used for the views class:
```py
path('test/', views.TestPage.as_view(), name='test'),
```

4. Then you are set to link the webpage where you want 
```html
<a href="{% url 'extralife' %}" class="btn btn-secondary my-2">More info</a>
```