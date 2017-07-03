## The following needs to be done when we deploy Nadine 2.0
- Migrate Data:
    ```./manage.py migrate```
- Run the Billing Batch:
    ```./manage.py billing_batch_run --delete-open```
- Install new CRONTAB:
   ```./manage.py crontab add```
