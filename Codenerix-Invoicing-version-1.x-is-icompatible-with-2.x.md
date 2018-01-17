Version 2.x from this package are not compatible with version 1.x, make sure you setup your requrements.txt with django-codenerix-invoicing<2 so it won't upgrade to version 2 without you doing the right migration.

Version 2.x is incompatible with version 1.x since:
* Removed ProductStock.
* Removed StockMovement.
* Removed SotckMovementProduct.
* Removed relation of SalesOrder with Storage.
* PurchaseLineAlbaran is related with ProductUnique.
* Some economic/financial fields using FloatFields have been changed to DecimalFields so economic and financial data is calculated as expected.