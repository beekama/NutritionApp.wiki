Goto the [USDA Website](https://fdc.nal.usda.gov/download-datasets.html), download the **FNDDS** data set and the **Supporting data for Downloads** and unpack both into the *"helper\_scripts"*-directory. Then execute the ``make_db.py``-script. (sqlite3 + python3 is required for this).

Move the resulting *food.db* to ``$PROJECT_ROOT/app/src/main/res/raw``.

Alternatively, download the [prebuilt database](https://media.atlantishq.de/food.db) to the same location.