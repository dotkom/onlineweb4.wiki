Authentication includes a custom user object which is build on django's AbstractUser: https://docs.djangoproject.com/en/dev/topics/auth/customizing/#extending-django-s-default-user

----

### Email problems

During the first months of ow4, a lot of problems were discovered with the user emails. Most of these are now straightened out, but some users are still found to be without emails as late as end of january 2014.

In order to check which users are lacking emails and how to fix it, use these commands in the django shell:

```
In [59]: for user in users:
   ....:  print user,
   ....:  print user.get_emails()
   ....:
Hanne Drevland Kolstad [<Email: hannedkolstad@gmail.com>]
Håkon Måløy [<Email: hakonmaa@gmail.com>]
Kjetil Dahlen [<Email: kjetidah@stud.ntnu.no>]
Kristian Skog [<Email: krskog@stud.ntnu.no>]
Lars Hestman [<Email: hestman@stud.ntnu.no>]
Lars Liverød Andersen [<Email: larsland@stud.ntnu.no>]
Robin Tordly [<Email: tordly@stud.ntnu.no>]
Simeon Laberg Georgiev [<Email: simeonlg@stud.ntnu.no>]
Simon Slyngstad [<Email: simonssl@stud.ntnu.no>]
Sondre Hjetland [<Email: sondrehj@stud.ntnu.no>]
Ørjan Helstrøm [<Email: orjan.helstrom@gmail.com>]

In [60]: users = User.objects.filter(email = '')

In [61]: for user in users:
   ....:  email = user.get_email()
   ....:  email.save()
   ....:

In [62]: users = User.objects.filter(email = '')

In [63]: users

Out[63]: []
```