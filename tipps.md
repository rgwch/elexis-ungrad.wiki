## upper/lower case tablenames in mysql on a linux server

There's a constant irritation, since uper/lower case was not applied consequently, and especially, if a developer uses a windows machine, sometimes acces simply doesn't work.
So better use only lower case in table names.

But if you have already an Elexis database with upper case? or even mixed case? No Problem in Windows, but in Linux do the following:

 * Make a complete dump of the database
 * drop the database
 *  enter the variable "lower_case_table_names=1" in my.cnf in the section [mysqld]
 * restart the mysql server
 * restore the database

Then all table names will be consistently lower case, and queries will be transformed into lower case.

Note: lower_case_table_names=2 doesn't work on linux. The mysql server resets this always to 0 on startup. But the value 1 is ok and works as expected.

[reference: mysql docs](http://dev.mysql.com/doc/refman/5.7/en/identifier-case-sensitivity.html)


### Note: Easier way:
if you use nodejs/npm, there's an easier way: [normalize_mysqldb](https://www.npmjs.com/package/@rgwch/normalize_mysqldb)



