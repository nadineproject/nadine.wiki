## The following needs to be done when we deploy Nadine 2.0
- Migrate Data:
    ```./manage.py migrate```
- Generate new bills:
    ```./manage.py generate_bills --regenerate --retroactive```
- Upload new Documents for signing