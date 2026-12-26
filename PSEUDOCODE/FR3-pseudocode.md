# FR3: Passenger Details and Add-ons

```
START
  SET i = 1
  SET totalAddOnCost = 0
  WHILE i <= numberOfPassengers DO
    REPEAT
      INPUT name, passportOrIC, DOB, email, phone
    UNTIL required details are valid
    INPUT addExtraServices // YES / NO
    IF addExtraServices = YES THEN
      INPUT baggageOptions, mealOptions
      SET totalAddOnCost = totalAddOnCost + addOnCost
    ENDIF
    SAVE passenger details to passengerList[i]
    SET i = i + 1
  ENDWHILE
  DISPLAY "Passenger details saved."
  DISPLAY totalAddOnCost
END
```
