# FR1: Search and Filter Flight

```
START
 REPEAT
   INPUT origin, destination, date, passengers, optionalFilters
   IF inputs are valid THEN
      flights = SEARCH_FLIGHTS(origin, destination, date, passengers)
      flights = APPLY_FILTERS(flights, optionalFilters) // price, airline, cabin class
      IF flights is not empty THEN
        DISPLAY flights
        searchAgain = FALSE
      ELSE
        DISPLAY "No flights match your search and filters"
        INPUT searchAgain // YES / NO
      ENDIF
   ELSE
      DISPLAY "Invalid search criteria"
      searchAgain = TRUE
   ENDIF
 UNTIL searchAgain = FALSE
END
```
