#  polywc-data-table

The _polywc-data-table_ is an HTML Table with pagination.

## Demo example

A running example of the data-table is available [here](http://donpir.github.io/polywc-data-table/).

## Getting Started

A brief tutorial on how to install and use the polywc-data-table.

#### Bower Installation

You can include the polywc-data-table web-component directly by using bower. Within a command line windows type the following instruction to install the last available release:

    bower install polywc-data-table

#### Include JavaScript file

In order to use the library, you need to have polymer installed and linked in the HTML page head section:

    <!-- POLYMER --> 
    <link rel="import" href="bower_components/polymer/polymer.html">
    <script type="text/javascript" src="bower_components/webcomponentsjs/webcomponents-lite.min.js"></script>

Then, add the reference to the data-table:

    <!-- POLYWC-DATA-TABLE -->
    <link rel="import" href="bower_components/polywc-data-table/polywc-data-table.html">
    <link rel="import" href="bower_components/polywc-data-table/polywc-data-source-array.html">

The data-table can load data from various sources (i.e., array, restful services). The second import (polywc-data-source-array) links the source array able to use data from a javascript array.

#### Create data-table

In order to use the library you need to type the following:

     <polywc-data-table id="tblBooks" caption="List of books" 
             headers='["id", "Author", "Title", "Year"]'
             fields='["id", "author", "title", "year"]'
             show-pager>
         <polywc-data-source-array id="dsArray"></polywc-data-source-array>
     </polywc-data-table>

The polywc-data-table is the table with its captions (attribute "caption"). The attributes are:

   * headers: an array of strings that indicates the label to display in the table header;
   * show-pager: when specified, it shows the pager at the bottom of the table;
   * fields: an array of string that specifies the 

Notice that 

## License

The library has released with the LGPL license. For further details see the [README](https://github.com/donpir/polywc-data-table) file.