Lei av at `manage.py test` spytter ut et tonn med coverage statistikk?

Putt `NOSE_ARGS = []` i local.py


For å hindre testene i å starte scheduler, f.eks. fra FeedbackMail?

Putt `FEEDBACK_MAIL_SCHEDULER = False` i local.py

For og fjerne output fra databasen og south legg til følgende i slutten av local.py

```
LOGGING = {    
    'version': 1, 
    'disable_existing_loggers': False, 
    'filters': {  
        'require_debug_false': {
            '()': 'django.utils.log.RequireDebugFalse'
        }
    },
    'handlers': {
        'null':{
            'level': 'DEBUG',
            'class': 'logging.NullHandler',
        }
    },
    'loggers': {
        'django.db' : {
        'handlers' : ['null'],
        'level' : 'DEBUG',
        'propagate': False,
        },
        'south' : {
        'handlers' : ['null'],
        'level' : 'DEBUG',
        'propagate': False,
        }
    }
}
```