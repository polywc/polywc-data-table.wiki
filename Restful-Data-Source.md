This Section explains how to use the data table with pagination, retrieving JSON data from a restful service.

## Design principles

The data-table has been designed by decoupling the visualisation part (e.g., HTML) from the details of the data source to retrieve data. This is explicitly evident in the library usage. Indeed, it is always present a data-source element nested within the poly-data-table element as in the following pseudo code:

     <polywc-data-table id="..." headers="..." fields="..." >
         <data-source ... />
     </polywc-data-table>

The data-source is very dependent on how data have been stored (e.g., array, restful service), but it has standard methods. For instance, the itemsLoad function takes the page number and the number of items to display; it returns the items.  The data-table depends on the standard functions provided by the data-source web-component. For instance, it calls the itemsLoad function defined by the data-source.

