All templates have to be upgraded to the django 1.5 format. You can do this with the following bash snippet;

```bash
find . -type f -print0 | xargs -0 sed -i -r -e "s#\{% url ([a-zA-Z0-9_.:-]+)#\{% url '\1'#g"
```

Finally, remember to upgrade your pythonenv;

```bash
pip install -U -r requirements.txt
```