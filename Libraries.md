##Log

Log library support to do application log.

Mustafa's Log has two log methods

 ```
Library.log.add("log datas") #add log

Library.log.clear #clear all log files
 ```

##Database

DB library only support MySQL.

First of all you should open connection with DB.

 ```
Library::Database.open
#or
Library::Database.open("mysql://#{user}@#{host}/#{schema}", Library::DatabaseType::Mysql)
 ```

to get db instance you should use "db" method.

 ```
Library::Database.db.select_all("test") //select * from test
 ```

and finally you should close connection.

 ```
Library::Database.close
 ```

That's all.

###Database Method's Guide

```
###
# this method is to run query
### 
def query(query_string : String) : Array(Hash(String, String))

###
# this method is to select following columns from table
### 
def select(select_columns : String, from : String, where = "true") : Array(Hash(String, String))

###
# this method is to select * from table
### 
def select_all(from : String, where = "true") : Array(Hash(String, String))

###
# this method get table row count
### 
def select_table_count(table : String)

###
# this method get "where" following table row count
###
def select_count(table : String, where : String)

###
# insert table
### 
def insert(table : String, values : Array(DB::Any))

###
# delete from table where
### 
def delete(table : String, where = "false")
 ```

####Guide return value

 ```
puts return_val[row_count(Int32)][column_name(String)] #=> column_value
 ```

Example;

 ```
puts return_val[0]["name"] #=> 0. row "name" column
 ```

