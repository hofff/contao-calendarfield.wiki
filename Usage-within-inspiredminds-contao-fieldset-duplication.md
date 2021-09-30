Using the calendarfield with `inspiredminds/contao-fieldset-duplication`:

- add an separate jQuery file, e.g 'j_fieldset_duplication_calendarfield_re-init' with teh following content:

````
<script>
jQuery(document).ready(function()
{
  $(document).on("fieldset-cloned", function(event, data)
  {
    $.each(data[0].childNodes, function(index)
    {
      if ($(this).hasClass("widget-calendar"))
      {
        let id = $(this).children('div').first().attr("id");
        flatpickr("#" + id, 
        {
          "locale": "de",
          "dateFormat": "d.m.Y",
          "wrap": true,
        });
      }
    });
  });
});
</script>
````

Adjust the flatpickr configuration if needed.