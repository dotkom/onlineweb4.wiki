Lei av at `manage.py test` spytter ut et tonn med coverage statistikk?

Putt `NOSE_ARGS = []` i local.py


For å hindre testene i å starte scheduler, f.eks. fra FeedbackMail?

Putt `FEEDBACK_MAIL_SCHEDULER = False` i local.py