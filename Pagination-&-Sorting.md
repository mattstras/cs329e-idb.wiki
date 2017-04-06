# Pagination and Sorting:

For our table formatting we used the jquery plugin located in the file jquery.js. Along with this, we used CDN's to link to different styling and script files provided by datatables.net to give our tables the overall format present. With this, we can simply give our table an id and do a function call below in a script file to apply the formatting to the table. In this function call below 
`$.extend( $.fn.dataTable.defaults, {
    	responsive: true } );
 
	$(document).ready(function() {
    	$('#example').DataTable({
	"iDisplayLength": 3,
	"bFilter": false,
	"bInfo": false,
	"bLengthChange": false
	}); } );`
we further customized the table by setting page length to 3 and removing clutter such as the search bar and page results drop down that were not necessary for tables of our size.