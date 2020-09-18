***Welcome to the Tableau-Row-Level-Security wiki!***



###### In Tableau, row-level-security (RLS) enables you to use group membership or execution context to control access to rows in Tableau workbook views. Restriction on access to rows is different from permission, but different context on the same Tableau workbook data. An example of RLS is the sales organization's territory sales workbook data. The salesperson (manager) in the different territories is limited to view their own sales in Tableau, global sales executives are able to view the sales in Tableau workbook for the overall performance of all territories. ######
###### Let me walk through the SQL Server sample database AdventureWorks2019 and demonstrate the approaches and techniques to achieve Tableau RLS. Tableau provides a flexible approach to either build the RLS in the existing database or on Tableau server, or a hybrid approach on both. The key to row-level-security is the user’s data entitlement. The approaches are for Tableau Desktop and Tableau server, for live connections, or Tableau extracts, certain cases require a live connection, not the extracts, it is noted in the below relevant section. For Tableau online, the user name is a unique email address, it is not typically the user identity on the data source, the approach of Tableau RLS mainly leverages active directory, LDAP and establish the entitlement between the user(s) and data, that is why it is not for Tableau online.  Leverage relational database table(s) join and Tableau user filter through the calculated field(s). ######

###### 1.	In the AdventureWorks2019 database, table sales.SalesTerritory Year-to-Date Sales data is aggregated at territory (TerritoryID, Name), countries, groups.  ######
######        Sample data in Sales.SalesTerritory is shown in Figure 1. ######  
 ![]("/ImageFiles/Figure 1.jpg)
