```python
from django_http_cache_control_view.views import HttpCacheControlMixin

class MyView(HttpCacheControlMixin,...):
    http_cache_control_max_age = 60
```

```python
class MyView(HttpCacheControlMixin,...):
    def get_http_cache_control_max_age(self):
        return 60
```
