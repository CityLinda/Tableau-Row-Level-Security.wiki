***Welcome to the Tableau-Row-Level-Security wiki!***



###### In Tableau, row-level-security (RLS) enables you to use group membership or execution context to control access to rows in Tableau workbook views. Restriction on access to rows is different from permission, but different context on the same Tableau workbook data. An example of RLS is the sales organization's territory sales workbook data. The salesperson (manager) in the different territories is limited to view their own sales in Tableau, global sales executives are able to view the sales in Tableau workbook for the overall performance of all territories. ######
###### Let me walk through the SQL Server sample database AdventureWorks2019 and demonstrate the approaches and techniques to achieve Tableau RLS. Tableau provides a flexible approach to either build the RLS in the existing database or on Tableau server, or a hybrid approach on both. The key to row-level-security is the user’s data entitlement. The approaches are for Tableau Desktop and Tableau server, for live connections, or Tableau extracts, certain cases require a live connection, not the extracts, it is noted in the below relevant section. For Tableau online, the user name is a unique email address, it is not typically the user identity on the data source, the approach of Tableau RLS mainly leverages active directory, LDAP and establish the entitlement between the user(s) and data, that is why it is not for Tableau online.  Leverage the relational database table(s) join and Tableau user filter through the calculated field(s). ######

###### 1.	In the AdventureWorks2019 database, table sales.SalesTerritory Year-to-Date Sales data is aggregated at territory (TerritoryID, Name), countries, groups.  ######
######        Sample data in Sales.SalesTerritory is shown in Figure 1. ######  
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure1.jpg)
###### To implement RLS, each Salesperson is assigned to an individual sales territory, Northwest, Central, Southwest, Canada, France, Germany, Australia, United Kingdom. With RLS, territorial sales data in Tableau's workbook view will be only visible to their respective Salesperson who logged on with their user identity. For the global sales executive who is assigned to multiple territories, he or she will be able to view multiple sales territories via Tableau view(s). ######

###### By leveraging relational database table(s) joins, the departmental data mart includes the join between sales.SalesTerritory and sales.Entitlement table on SalesTerritory primary key TerritoryID as shown in Figure 2, sample data from join query result is shown in Figure 2 – Data. This is the direct linking of entitlements for the user in the database tables. There can also be a set of entitlements to a “role”, then the user is separately linked to a role(or roles), it allows more flexibility user can be assigned or removed from the role seamlessly while still maintaining the role and its entitlements. ######

###### As you may see in the example here, Salesperson Sam Young is assigned to Territory 1 and Territory 2 (column TerritoryID), Northwest and Northeast(column Name) in North America, his data entitlement allows him to view these two territories,  below Figure 5 shows total SalesYTD sums up to $10,289,364 in the Tableau view. ###### 
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%202.jpg)
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%202%20-%20Data.jpg) 
###### With the database level data entitlement(s), how does Tableau manage the logon user (UserID) and the data entitlement?  In Tableau desktop, you can leverage Tableau user function USERNAME() to define a calculated field (User Filter) to filter the Salesperson, then add the user filter into filter pane to return “Ture”, as shown in Figure 3, Figure 4. In the Workbook data source, add the Filter from the filter selection menu and select “User Filter” and check “True” as the return value (Figure 5.), then on Figure 6 shows Salesperson Sam Young’s sales view.  ###### 
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%203.jpg)
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%204.jpg) 
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%205.jpg)
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%206.jpg)
###### Next, what if SalesPerson Sam Young is promoted as a global executive who oversees overall sales? This is “All Access” (can see everything) scenario. The following Figure 7 shows Sam Young’s data entitlement has circumvented to all territories through database joins (setup), the entitlement view is data-driven, dynamic. ######

![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%207.jpg)
###### With the relational database tables and Tableau user function for user filtering and mapping to approach Row Level security, the user only sees his or her entitlement data in the Tableau workbook view. This is convenient and easy to understand, it can be used in both Live connection and Tableau extracts. However, it involves on-going user maintenance for whoever joining, leaving, or changing their job role that resulted in the revised data entitlement(s). The published workbook should be locked down (disabling download and web editing) to prevent the user filter from removing or modifying. You may also want to consider a separate published data source. ######
###### 2.	Leverage Tableau group value to establish filter(s). This approach assumes Tableau user(s) and group(s) are synced up with the Corporate Active directory group or LDAP. Tableau user function ISMEMBEROF(“group value”) provides the True or False for the current logon user’s group membership. Using the calculated field filter, the mapping between the group(s) and the territory entitlements(s) is established, by applying this calculated fields as a filter, row-level access in the Tableau view is restricted. ######
###### In the AdventureWork 2019 database table sales.SalesTerritory, mapping between the groups (Name) and territories is shown in Figure 8. ######
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%208.jpg)
###### The Tableau calculated field filter mapping implementation is defined in Figure 9. ######
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%209.jpg)
###### To enable the filter for group entitlement(s), you have to add data source filter with the calculated field and select the filter value as “True” ######
![](https://github.com/CityLinda/Tableau-Row-Level-Security/blob/master/ImageFiles/Figure%2010.jpg)


