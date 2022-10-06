# Welcome to the DatabaseHandler wiki!

## Getting Started
Add your database connection in this file MySQL/Database.php

```
$this->servername = "localhost";	# host
$this->username = "root";		# user
$this->password = "";			# password
$this->dbname = "giftcards";		# database name
```

## Functions
**prepareStatement('sql_query')** - this function prepares the sql query. It takes the query string as an argument and returns 1 or an App\Custom\Error.

**executeStatement ($arrayofvalues, $bindingstring)** - this function executes the sql query and takes 2 arguments, 1st argument is an array of values, 2nd argument is the binding string of those values in the order they appear in 1st argument. It returns 1 or an App\Custom\Error.

**fetchRow()** - this function returns an array for the query executed (for a select query). It takes no arguments.

**fetchAll()** - this function returns an array of arrays for the query executed (for a select query). It takes no arguments.

**closeConnection()** - this function closes the database connection. It takes no arguments.

## Using the package

### SELECTING ROWS WITH A WHERE CLAUSE
Below we are going to select rows where the column id is equal the given id.

```
require ('MySQL/DatabaseHandler.php');

$dbhandler = new DatabaseHandler();

$sql = $dbhandler->prepareStatement ('SELECT * FROM table WHERE id = ?');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// the id is 12345 and we're going to bind it to an integer represented by 'i'
$sql = $dbhandler->executeStatement ([12345], 'i');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// fetching a single row - this will return an array 
// e.g. ['id' => 12345, 'name' => 'Yung', 'lastname' => 'Cet']
$sql = $dbhandler->fetchRow();

// fetching all rows - this will return an array of arrays
// e.g. [['id' => 12345, 'name' => 'Yung', 'lastname' => 'Cet'], ['id' => 12345, 'name' => 'Ray', 'lastname' => 'Carr']]
$sql = $dbhandler->fetchAll();

// looping through the array and printing the rows
foreach ($sql as $column)
{
    echo $column;
}

// close the connection
$dbhandler->closeConnection();
```

### SELECTING ROWS WITHOUT A WHERE CLAUSE
Below we're going to select all rows in a given table

```
require ('MySQL/DatabaseHandler.php');

$dbhandler = new DatabaseHandler();

$sql = $dbhandler->prepareStatement ('SELECT * FROM table');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// since there is no where clause we pass empty params
$sql = $dbhandler->executeStatement ([], '');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// fetching all rows - this will return an array of arrays
// e.g. [['id' => 12345, 'name' => 'Yung', 'lastname' => 'Cet'], ['id' => 12345, 'name' => 'Ray', 'lastname' => 'Carr']]
$sql = $dbhandler->fetchAll();

// looping through the array and printing the rows
foreach ($sql as $row)
{
    foreach ($row as $column)
    {
        echo $column;
    }
}

$dbhandler->closeConnection();
```

### INSERTING ROWS

```
require ('MySQL/DatabaseHandler.php');

$dbhandler = new DatabaseHandler();

$sql = $dbhandler->prepareStatement ('INSERT INTO table (name,lastname,email) VALUES (?,?,?)');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// the name, lastname, and email are all string, therefore we're going to bind these parameters as 'sss', s = string
// since this will only return 1 on success, we only check if an error occurred, if not it means it was success
$sql = $dbhandler->executeStatement (['Yung', 'Cet', 'young.cet@gmail.com'], 'sss');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

$dbhandler->closeConnection();
```

### UPDATING ROWS

```
require ('MySQL/DatabaseHandler.php');

$dbhandler = new DatabaseHandler();

$sql = $dbhandler->prepareStatement ('UPDATE table SET status = ? WHERE id = ? AND email = ?');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// the id is an integer and the email is a string, therefore we're going to bind these parameters as 'is', i = integer, s = string
// since this will only return 1 on success, we only check if an error occurred, if not it means it was success
$sql = $dbhandler->executeStatement ([12345, 'young.cet@gmail.com'], 'is');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

$dbhandler->closeConnection();
```

### DELETING ROWS

```
require ('MySQL/DatabaseHandler.php');

$dbhandler = new DatabaseHandler();

$sql = $dbhandler->prepareStatement ('DELETE FROM table WHERE id = ? AND email = ?');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

// the id is an integer and the email is a string, therefore we're going to bind these parameters as 'is', i = integer, s = string
// since this will only return 1 on success, we only check if an error occurred, if not it means it was success
$sql = $dbhandler->executeStatement ([12345, 'young.cet@gmail.com'], 'is');
if (App\Custom\Error::IsAnError ($sql))
{
    // handle error
   // $sql->GetError(); 
   // $sql->GetErrorCode();
}

$dbhandler->closeConnection();
```