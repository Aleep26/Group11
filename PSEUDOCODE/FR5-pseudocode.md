# FR5: View, Manage or Cancel Booking

```
START
  INPUT bookingReference, email
  FIND booking matching bookingReference and email
  IF booking is found THEN
    DISPLAY booking details
    INPUT action // View / Update / Cancel
    IF action = "Cancel" THEN
      IF eligible under policy THEN
          SET booking status = CANCELLED
          RELEASE seats
          DISPLAY "Booking cancelled."
      ELSE
          DISPLAY "Cannot cancel under policy rules."
      ENDIF
    ELSE IF action = "Update" THEN
      INPUT newEmail, newPhoneNumber
      SAVE new contact details
      DISPLAY "Contact updated."
    ELSE
      DISPLAY "Viewing completed."
    ENDIF
  ELSE
    DISPLAY "No matching booking found."
  ENDIF
END
```
