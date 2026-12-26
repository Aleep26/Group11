# FR2: Select Flight and Seat

```
START
  INPUT selectedFlight
  LOAD cabinMap
  DISPLAY cabinMap
  SET i = 1
  WHILE i <= numberOfPassengers DO
    REPEAT
      INPUT seatNumber for passenger i
      IF seatNumber is valid AND unoccupied THEN
         SAVE seatNumber for passenger i
         isValidSeat = TRUE
      ELSE
         DISPLAY "Seat is invalid or occupied."
         isValidSeat = FALSE
      ENDIF
    UNTIL isValidSeat = TRUE
    SET i = i + 1
  ENDWHILE
  LOCK selected seats temporarily
  DISPLAY "Flight and seats selected successfully."
END
```
