# Sync commonly used:
The most common Sync methods that I use, could be a quick reference for you..

```js
  createConnectionSync
  connectedSync (MysqlConnection::ConnectedSync)
  escapeSync (MysqlConnection::EscapeSync)
  querySync (MysqlConnection::QuerySync)
  lastInsertIdSync (MysqlConnection::LastInsertIdSync)
  closeSync (MysqlConnection::CloseSync)
  fetchAllSync (MysqlResult::FetchAllSync)
  numRowsSync (MysqlResult::NumRowsSync)
```
  
## Sync example:
In some cases it's more convenient to use the synchronous way. A quick example:

```js
  var mysql = require('mysql-libmysqlclient'),
      conn;
      
  conn = mysql.createConnectionSync();
  conn.connectSync('host', 'user', 'password', 'database', port);
  
  if (!conn.connectedSync()) {
    console.log('no connection');
    process.exit(1);
  }
  
  var query = conn.querySync('SELECT answer FROM is WHERE superman='" + conn.escapeSync('alive?') + "');
  console.log(query.fetchAllSync());
  console.log(query.numRowsSync());
  
  conn.closeSync();
```

## Api
 A quick way to learn about the api, for more in dept information visit the [Api page]: http://sannis.github.com/node-mysql-libmysqlclient/api.html

```js
  Mysql-Libmysqlclient
    createConnectionSync                Create connection to database

  Mysql_bindings_connection
    MysqlConnection::New                Creates new MysqlConnection object
    MysqlConnection::ConnectErrnoGetter Gets last connect error number
    MysqlConnection::ConnectErrorGetter Gets last connect error string
    MysqlConnection::AffectedRowsSync   Gets number of affected rows in previous operation
    MysqlConnection::AutoCommitSync     Sets autocommit mode
    MysqlConnection::ChangeUserSync     Changes the user and causes the database to become the default
    MysqlConnection::CommitSync         Commits the current transaction
    MysqlConnection::Connect            Opens a new connection to the MySQL server
    MysqlConnection::ConnectSync        Opens a new connection to the MySQL server
    MysqlConnection::ConnectedSync      Returns current connected status
    MysqlConnection::CloseSync          Closes database connection
    MysqlConnection::DebugSync          Performs debugging operations
    MysqlConnection::DumpDebugInfoSync  Dump debugging information into the log
    MysqlConnection::ErrnoSync          Returns the last error code
    MysqlConnection::ErrorSync          Returns a string description of the last error
    MysqlConnection::EscapeSync         Escapes special characters in a string for use in an SQL statement, taking into account the current charset of the connection
    MysqlConnection::FieldCountSync     Returns the number of columns for the most recent query
    MysqlConnection::GetCharsetSync     Returns a character set object
    MysqlConnection::GetCharsetNameSync Returns a character set name
    MysqlConnection::GetClientInfoSync  Returns the MySQL client version and information
    MysqlConnection::GetInfoSync        Returns the MySQL client, server, host and protocol version and information
    MysqlConnection::GetInfoStringSync  Retrieves information about the most recently executed query
    MysqlConnection::GetWarningsSync    Gets result of SHOW WARNINGS
    MysqlConnection::InitSync           Initializes MysqlConnection
    MysqlConnection::InitStatementSync  Initializes a statement and returns it
    MysqlConnection::LastInsertIdSync   Returns the auto generated id used in the last query
    MysqlConnection::MultiMoreResultsSync Checks if there are any more query results from a multi query
    MysqlConnection::MultiNextResultSync  Prepare next result from multi_query
    MysqlConnection::MultiRealQuerySync Performs a multi_query on the database
    MysqlConnection::PingSync           Pings a server connection, or tries to reconnect if the connection has gone down
    MysqlConnection::Query              Performs a query on the database
    MysqlConnection::QuerySync          Performs a query on the database
    MysqlConnection::RollbackSync       Rolls back current transaction
    MysqlConnection::RealConnectSync    Opens a new connection to the MySQL server
    MysqlConnection::RealQuerySync      Executes an SQL query
    MysqlConnection::SelectDbSync       Selects the default database for database queries
    MysqlConnection::SetCharsetSync     Sets the default client character set
    MysqlConnection::SetOptionSync      Sets options
    MysqlConnection::SetSslSync         Sets SSL options Used for establishing secure connections
    MysqlConnection::SqlStateSync       Returns the SQLSTATE error from previous MySQL operation
    MysqlConnection::StatSync           Gets the current system status
    MysqlConnection::StoreResultSync    Transfers a result set from the last query
    MysqlConnection::ThreadIdSync       Returns the thread ID for the current connection
    MysqlConnection::ThreadSafeSync     Returns whether thread safety is given or not
    MysqlConnection::UseResultSync      Initiates a result set retrieval
    MysqlConnection::WarningCountSync   Returns the number of warnings from the last query for the given link

  Mysql_bindings_result
    MysqlResult::New                    Creates new MysqlResult object
    MysqlResult::FieldCountGetter       Get the number of fields in a result
    MysqlResult::DataSeekSync           Adjusts the result pointer to an arbitary row in the result
    MysqlResult::FetchAll               Fetches all result rows as an array
    MysqlResult::FetchAllSync           Fetches all result rows as an array
    MysqlResult::FetchArraySync         Fetch a result row as an array
    MysqlResult::FetchFieldSync         Returns meta-data of the next field in the result set
    MysqlResult::FetchFieldDirectSync   Fetch meta-data for a single field
    MysqlResult::FetchFieldsSync        Returns an array of objects representing the fields in a result set
    MysqlResult::FetchLengthsSync       Returns the lengths of the columns of the current row in the result set
    MysqlResult::FetchObjectSync        Fetch a result row as an object
    MysqlResult::FieldSeekSync          Set result pointer to a specified field offset
    MysqlResult::FieldTellSync          Returns the position of the field cursor
    MysqlResult::FreeSync               Frees the memory associated with a result
    MysqlResult::NumRowsSync            Gets the number of rows in a result

  Mysql_bindings_statement
    MysqlStatement::New                 Create new MySQL statement object
    MysqlStatement::PrepareSync         Prepare statement by given query
```