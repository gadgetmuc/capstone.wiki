 |Tables_in_shoppinglist|
|-----------------------------|
|articles|                    
|doctrine_migration_versions| 
|shopping_lists|              
|user_data|                   

mysql> describe user_data;
| Field    | Type        | Null | Key | Default | Extra          |
|----------|-------------|------|-----|---------|----------------|
| userid   | int(11)     | NO   | PRI | NULL    | auto_increment |
| username | varchar(30) | NO   |     | NULL    |                |
| email    | varchar(50) | NO   |     | NULL    |                |
| password | varchar(50) | NO   |     | NULL    |                |

mysql> describe shopping_lists;
| Field           | Type         | Null | Key | Default | Extra          |
|-----------------|--------------|------|-----|---------|----------------|
| shoppinglistid  | int(11)      | NO   | PRI | NULL    | auto_increment |
| articlelist     | mediumtext   | YES  |     | NULL    |                |
| writepermission | varchar(255) | YES  |     | NULL    |                |
| readpermission  | varchar(255) | NO   |     | NULL    |                |
| userid          | int(11)      | NO   |     | NULL    |                |

mysql> describe articles;
| Field              | Type         | Null | Key | Default | Extra          |
|--------------------|--------------|------|-----|---------|----------------|
| articleid          | int(11)      | NO   | PRI | NULL    | auto_increment |
| articledescription | varchar(255) | NO   |     | NULL    |                |
| price              | int(11)      | NO   |     | NULL    |                |
| storageplace       | varchar(10)  | NO   |     | NULL    |                |
| articlecategory    | varchar(255) | NO   |     | NULL    |                |
