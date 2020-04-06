Use 2 calenderfields and create the dependcy. If a date in the first fiel `ctrl_19` is selected, this should be the minimum date of the second field `ctrl_20` (e.g. both should only be in the future).

Add a field of type "HTML code" to the form with the following content:

```javascript
<script>
jQuery(function($) {
	$( document ).ready(function() {
	    $("#ctrl_19").datepicker().on( "change", function() {
			$("#ctrl_20").datepicker( "option", "minDate", $.datepicker.parseDate( "dd.mm.yy", this.value ) );
	    });
	});
});
</script>
```

If the second date should always be +1 day of the selected date:

```javascript
<script>
jQuery(function($) {
	$( document ).ready(function() {
	    $("#ctrl_19").datepicker().on( "change", function() {
			var date = $.datepicker.parseDate( "dd.mm.yy", this.value);
			$("#ctrl_20").datepicker( "option", "minDate", new Date(date.getFullYear(), date.getMonth(), date.getDate() + 1));
	    });
	});
});
</script>
```
