
```
from easy_db import *

# Create database
database = create("databse1.db")

print(create.version)

# Create database
database.init_db()

#create table
database.create_table("tabla1", ["name", "age"])

#Add item to database
database.add_element(table_name="tabla1", coloumn_name=["name", "age"], contents=["Jack", 15])
database.add_element(table_name="tabla1", coloumn_name=["name", "age"], contents=["david", 10])

#replace item in database
database.update_row("tabla1", coloumn_name="name", new_value="kispista", condition="id=1")

#Delete item from database
database.delete_row(table_name="tabla1", condition="name='Jack'")

#Return important infos from database
infos = database.get_db_info("tabla1", coloumn_name=["name", "age"])

```
## templates:
```
temp = templates(db_name="temp.db", debug_mode=True)

temp.shop()
temp.chat()
temp.login()
```