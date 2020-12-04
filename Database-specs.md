## Overview
|Tables_in_shoppinglist|
|-----------------------------|
|articles|                    
|doctrine_migration_versions| 
|shopping_lists|              
|user_data|                   

## user_data table
| Field    | Type        | Null | Key | Default | Extra          |
|----------|-------------|------|-----|---------|----------------|
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| username | string      | NO   |     | NULL    |                |
| email    | string      | NO   |     | NULL    |                |
| password | string      | NO   |     | NULL    |                |
| list_id  | integer     | NO   |     | NULL    |                |


## shopping_lists table
| Field           | Type         | Null | Key | Default | Extra          |
|-----------------|--------------|------|-----|---------|----------------|
| id              | integer      | NO   | PRI | NULL    | auto_increment |
| listname        | string       | NO   |     | NULL    |                |
| shoppinglistid  | integer      | NO   |     | NULL    |                |
| amount          | integer      | NO   |     | NULL    |                |
| article_id      | integer      | NO   |     | NULL    |                |
| user_id         | integer      | NO   |     | NULL    |                |


## articles tables
| Field              | Type         | Null | Key | Default | Extra          |
|--------------------|--------------|------|-----|---------|----------------|
| id                 | integer      | NO   | PRI | NULL    | auto_increment |
| articledescription | string       | NO   |     | NULL    |                |
| price              | integer      | NO   |     | NULL    |                |
| storageplace       | string       | NO   |     | NULL    |                |
| articlecategory    | string       | NO   |     | NULL    |                |
| articleid          | integer      | NO   |     | NULL    |                |
