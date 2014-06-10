Lei av at `manage.py test` spytter ut et tonn med coverage statistikk?

Putt `NOSE_ARGS = []` i local.py


For å hindre testene i å starte scheduler, f.eks. fra FeedbackMail?

Putt `FEEDBACK_MAIL_SCHEDULER = False` i local.py

For og fjerne output fra databasen og south kopier hele `LOGGING` fra base.py inn i local og gjør følgende endringer:

Legg til under handler
``` 
        'null':{
            'level': 'DEBUG',
            'class': 'logging.NullHandler',
        }.
``` 
Legg til under loggers
``` 
    'django.db' : {
        'handlers' : ['null'],
        'level' : 'DEBUG',
        'propagate': False,
    },
    'south' : {
        'handlers' : ['null'],
        'level' : 'DEBUG',
        'propagate': False,
    },
}
```