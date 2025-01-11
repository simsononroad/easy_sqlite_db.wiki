- Tábla létrehozása: `[változó név] = create("[adatbázis név].db", [True/False])`
    - -> ELső index: database_name.db
    - -> Második index: 
        - `True`: Ki fogja írni hogy mit hajtott végre
        - `False`: Nem fogja ki írni hogy mit hajtott végre

Függvény meghívása: `[változó név].[függvény neve](függvény paraméterei)`

<a href="#példa">példa</a>

- `init_db(database_name)`
    - -> database_name: `str`
- `create_table(table_name, columns)`
    - -> database_name: `str`
    - -> table_name: `str`
    - -> columns: `list`

- `add_element(table_name, columns, content)`
    - -> database_name: `str`
    - -> table_name: `str`
    - -> columns: `list`
    - -> content: `list`
- `select_item(table_name, columns)`, visszatérési érték -> `list`
    - -> database_name: `str`
    - -> table_name: `str`
    - -> columns: `str`
- `update_row(table_name, coloumn_name, new_value, condition)`
    - -> database_name: `str`
    - -> table_name: `str`
    - -> coloumn_name: `str`
    - -> new_value: `str`/`int`
    - -> condition: `str`

- `delete_row(table_name, condition)`
    - -> database_name: `str`
    - -> table_name: `str`
    - -> condition: `str`
    - condition example
        > [oszlop neve] : '[érték]'
        
        > nev: 'david'

- `get_db_info(table_name, coloumn_name)`
    - -> table name: `str`
    - -> coloumn_name: `list`
    - return: tuple -> első elem: adatbázis neve || második elem: oszlopok neve || harmadik elem: sorok száma || negyedik elem: oszlopk száma


### Fejlesztőknek:
- Ez segíthet a fejlesztőknek ha csak tesztelni szeretnének és nem akarnak a nevekkel bajlódni

- `quick_start(coloumn_name)`
    - -> coloumn_name: `list`
    - Description
        - Ez megfogja csinálni az adatbázist `database.db` néven és létrehoz egy táblát `tables` néven.
        
- `quick_add(coloumn_name, contents)`
    - -> coloumn_name: `list`
    - -> contents: `list`

- `quick_select(coloumn_name)`
    - -> coloumn_name: `list`
- `quick_delete(condition)`
    - condition example
        > [oszlop neve] : '[érték]'
        
        > name: 'david'