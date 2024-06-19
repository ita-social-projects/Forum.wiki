
fixture region/activities/categories
``` fixture
python manage.py loaddata ./profiles/fixtures/regions.yaml
python manage.py loaddata ./profiles/fixtures/activities.yaml
python manage.py loaddata ./profiles/fixtures/categories.yaml

```
# insert 

``` insert
INSERT INTO public.authentication_customuser
("password", last_login, email, "name", surname, is_active, is_staff, is_superuser)
VALUES('', '', '', '', '', false, false, false);
```