DBMulticast
===========

A .NET application to handle running queries against multiple instances of SQLServer in parallel.  Recordsets returned from queries are merged into a single grids and displayed.

Install
-------

1. clone or fork the repository
2. Open DBMulticast.sln in VisualStudio (build script is a TODO)
3. Build the solution
4. Run the solution

Adding Servers
--------------
Right-Click on the Database Tree to Add/Edit/Delete servers or folders

![Add Server](http://patf.com/images/AddServer.png)

Running Queries against Multiple Servers (note the "ServerName" column... that tells you which server generated the result).

![Run Query](http://www.patf.com/images/RunQuery.png)

Use Text mode to view stored procedures
![Run Query](http://www.patf.com/images/sprocs.png)

Note: Ownership of this repo was transferred to [jamisonr](https://github.com/jamisonr/DBMulicast) in 2012.
