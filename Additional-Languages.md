# Using additional languages

Additional languages are contained in the `localization/` directory. They are titled with the two-country letter code, e.g., en.py, fr.py, etc. Additional languages can be created by modifying the dictionaries and output format and saving it as a new .py file.

### Creating new language files

It is suggested to copy an already existing language and modify it. Note that days of the week start with 0 on Monday and end with 6 for Sunday. For example, en.py has the following dictionary for weekdays:

```python
weekdays = {
    0: "Monday",
    1: "Tuesday",
    2: "Wednesday",
    3: "Thursday",
    4: "Friday",
    5: "Saturday",
    6: "Sunday"
}
```

The `formatted_date` variable in the file can be altered to match the country's format. For example, English would use "March 4" while Spanish would use "4 de marzo". Slightly more advanced Python string manipulation is required for this; if you are not sure how use `.format()` in Python, you may want to leave this as it is.