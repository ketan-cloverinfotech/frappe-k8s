## 1. Clean up the old DB/user (optional but safest)

Exec into the MariaDB pod:

```kubectl exec -it -n frappe deploy/mariadb -- \
  mysql -uroot -p
```

Enter the root password (probably admin as per your config).

Then in the MySQL shell, run:

-- Drop the old DB (if it exists)
DROP DATABASE IF EXISTS `_74e0951ded028790`;

-- Drop the site DB user (if it exists)
DROP USER IF EXISTS '_74e0951ded028790'@'%';

FLUSH PRIVILEGES;
EXIT;


If any of these say “doesn’t exist”, that’s fine.

2. Recreate the site jio (with force)

Now exec into the frappe-all pod:

kubectl exec -it -n frappe deploy/frappe-all -- bash
cd /home/frappe/frappe-bench


Make sure sites directory is there:

ls sites


Now create the site again, telling Frappe to overwrite any existing DB:

bench new-site jio \
  --db-host=mariadb \
  --mariadb-root-password=admin \
  --admin-password=admin \
  --force


--force is the key: it lets Frappe re-create the DB even if it existed before.

If this succeeds, you should now have:

ls sites
# ... you should see: apps.txt  common_site_config.json  jio  ...

3. Install your apps on jio

Still inside the frappe-all pod:

cd /home/frappe/frappe-bench

bench --site jio install-app erpnext
bench --site jio install-app erpnext_customization
bench --site jio install-app hdfc_integration_client
bench --site jio install-app icici_integration
