Middleware is a layer that wraps requests.

Read more about middleware here: [Middleware](https://docs.djangoproject.com/en/dev/topics/http/middleware/)
Read about custom middleware here: [Custom middleware](https://docs.djangoproject.com/en/dev/topics/http/middleware/#writing-your-own-middleware)

* * *

Currently middleware for onlineweb4 includes a way to raise Http403 and display the 403.html template found in the template base folder.

This is currently only used in apps/authentication/decorators.py