# Features

1. [Admin](https://github.com/RanaIsHere/cepheus-patron/wiki/Admin) =>
   * Register User
   * Report Printout
2. [EDP](https://github.com/RanaIsHere/cepheus-patron/wiki/EDP) =>
   * Register Patrons (members)
   * Adding Products
   * Adding Items from specific Products
   * Register Suppliers
3. [Operator](https://github.com/RanaIsHere/cepheus-patron/wiki/Operator) =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Features Highlighted

3. Operator =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Description

An user with operator privileges can only be used to process the information during a transaction either from patrons or from buying supplies for certain items. Operators are allowed to print invoices of their transactions, although it is not necessary for the operator to print an invoice for resupplying.

Due to this nature, having an Operator is necessary to run the market/store franchise. There are little chances of things going wrong within a transaction due to information being fully chosen by buttons and numbers.

# Usages

An Operator is a civilian-based employee, thus their level of privilege within the system is very minimal at best, although they are very necessary and required to run the entire system through sales and supplying stocks.

If an Operator clicks on their profile icon, they will only see two options, that being, settings and sign out. All privileges of Operator are only limited to the navbar below the header, in which they are:

```Home, Transactions, Supply, Reports```

Please make sure the data you are inputting is correct.

## Transactions

There are two different types of transaction in this application, but being the first and foremost is the transaction between the market and the patrons, and this is highlighted here. To sell an item, it is necessary for the stock to be above zero and visible within the store table below.

To sell an item, the Operator is required to choose a patron that they are currently serving as a part of their post. Since it is likely there may be many patrons in our market franchise, you can search for a customer by their name.

Upon choosing a patron, you are required to choose the items that the patrons wishes to purchase from your market/store. Simply clicking the 'Add to Cart' button will add it to the table on the far right, where you can control the quantity of the items. Make sure that this quantity is the same as the cart within the patron's side.

Once you have changed the quantity, you are able to see the total price and amount of items in the cart on the left form panel. The total price is calculated by the sub-total of the item by quantity, and the amount of items does not include the quantity of the items.

Once all information from the patron's side has been added to the transaction, feel free to add the transaction in the end and it will redirect you automatically to an invoice of the transaction. For further information on invoices, feel free to check the section down below.

## Supply

By default, adding an item from the EDP side will not have a value of item stocks. Thus, a supply request is needed in order for a customer to purchase an item from your market/store. This supply request also requires a supplier in order to work, and these comes from the privilege of an EDP.

Consult an EDP user, or log into an EDP account to add these necessary details.

To supply an item, it is somewhat similar to transaction with some differences. The first thing that the Operator needs to do, is to choose a supplier from the right table panel. You can search for a supplier in this table similar to the patron table in the previous section.

Once you have chosen a supplier, you need to choose the item that requires a new stock. Simply click the resupply button, and this will be chosen immediately. You can see that it has been selected from the left form panel, however, before you can request a resupply.

You need to specify the quantity of the stock you want to request, due to technical malfunction, you must use the up-and-down arrows on the right of the input once you hover over it. As a default, the request must have a minimum of 5 quantity.

The total price will be automatically calculated under the input. Once you are satisfied with the supply request information, simply click on the add supply button to submit the request. This will automatically add the stock to the item, as seen in the table below.

## Invoices

The privilege of an Operator allows the user to print out details of an transaction whether in the form of a patron transaction or supply request transaction. As usual, these reports can be accessed from the report button from the navbar with two options available to the Operator.

```Invoices, Stock Details```

Invoices will allow the operator to examine and print the transactions that has been done overtime with many patrons. You can find a specific invoice by searching for a specific Invoice ID, and usually, a customer will be given an invoice at the end of their transaction, thus, if needed, a patron can reach out to an operator to check their invoice.

Stock Details will allow the operator to examine and print the transaction thas been done overtime with many suppliers, and many items. You can also find a specific invoice details with the collection code, and within this stock details contains information about the item and the stocks that was added. 