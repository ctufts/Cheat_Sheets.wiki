MyISAM vs. InnoDB

* Storage Engines : The notes below are primarily in regards to the type of locking each engine uses
	* InnoDB
		* Uses row level locking
			* Performs better than MyISAM during concurrent write operations
	* MyISAM
		* Table level locking
			* Does not perform well during concurrent write operations
			* Provides protection and reliability if searching large portions of the table

* [OLTP](http://datawarehouse4u.info/OLTP-vs-OLAP.html) (On-line Transaction Processing): 
	* large number of short on-line transactions (INSERT, UPDATE, DELETE)
	* use InnoDB storage engine
* [OLAP] (http://datawarehouse4u.info/OLTP-vs-OLAP.html) (On-line Analytical Processing): 
	* relatively low volume of transactions
	* queries are often very complex
	* use MyISAM storage engine