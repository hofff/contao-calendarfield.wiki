Use 2 calenderfields and create the dependcy. If a date in the first fiel `ctrl_19` is selected, this should be the minimum date of the second field `ctrl_20` (e.g. both should only be in the future).

Add a field of type "HTML code" to the form with the following content:

````
<script>
jQuery(function($) {
	$( document ).ready(function() {
	    $("#ctrl_19").datepicker().on( "change", function() {
			$("#ctrl_20").datepicker( "option", "minDate", $.datepicker.parseDate( "dd.mm.yy", this.value ) );
	    });
	});
});
</script>
````
