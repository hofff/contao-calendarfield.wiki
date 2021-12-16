To only have a month picker follow this instruction:

- make acopy of the `form_calendarfield` template
- add the JavaScript after the `flatpickr.min.js` injection at the top of the template

  `$GLOBALS['TL_JAVASCRIPT'][] = 'bundles/hofffcalendarfield/flatpickr/plugins/monthSelect/index.js';`
- add the CSS after the `flatpickr.min.css` injection at the top of the template
  
  `$GLOBALS['TL_CSS'][] = 'bundles/hofffcalendarfield/flatpickr/plugins/monthSelect/style.css';`
- go to the flatpickr configuration section at the bottom of the template and add the following code below the `customConfiguration` part

````
plugins: [
  new monthSelectPlugin({
    shorthand: true,
    dateFormat: "F Y",
    theme: "dark"
  })
]
````

All information about the month picker plugin can be found here: https://flatpickr.js.org/plugins/#monthselectplugin