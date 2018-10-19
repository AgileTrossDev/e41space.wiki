So, I'm still learning all of this stuff, so this is where I'm stashing some reminders and recipes.

## Adding new Flask Extension
* Add the new extension to requirements.in, pip-compile, and then pip install
* Initialized new like Flask extensions in `app/__init__.py`




## JSON Web Token
JWT Token used for verification
```
import jwt
token = jwt.encode({'a': 'b'}, 'my-secret', algorithm='HS256')
jwt.decode(token, 'my-secret', algorithms=['HS256'])
```

## Send an E-mail
Snippet of code to send e-mail. Requires loading your flask-mail environment first.

```
from flask_mail import Message
from app import mail
msg = Message('test subject', sender=app.config['ADMINS'][0], recipients=['your-email@example.com'])
msg.body = 'text body'
msg.html = '<h1>HTML body</h1>'
mail.send(msg)
```
