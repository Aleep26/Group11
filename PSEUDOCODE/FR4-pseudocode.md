# FR4: Payment and Confirmation

```
START
  SET totalFare = baseFare + seatCharges + totalAddOnCost
  DISPLAY fare summary
  REPEAT
    INPUT paymentMethod, paymentDetails
    PROCESS payment
    IF payment is successful THEN
      GENERATE unique bookingReference
      MARK seats as occupied
      SAVE booking status as CONFIRMED
      DISPLAY "Booking confirmed" and bookingReference
      paymentDone = TRUE
    ELSE
      DISPLAY "Payment failed"
      INPUT retryPayment // YES / NO
      IF retryPayment = NO THEN
        RELEASE locked seats
        DISPLAY "Booking not completed. Seats have been released."
        paymentDone = TRUE
      ELSE
        paymentDone = FALSE
      ENDIF
    ENDIF
  UNTIL paymentDone = TRUE
END
```
