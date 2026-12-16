# Sample Travel Support Policy (fictional, for exercises)

1. Cancellation more than 24 hours before departure: refund of 90% of the fare.
2. Cancellation between 6 and 24 hours before departure: refund of 50% of the fare.
3. Cancellation less than 6 hours before departure: no refund.
4. Tickets with the "Flexi" add-on can change the travel date once, free of charge, up to 6 hours before departure.
5. If the operator cancels the bus, the traveller receives a 100% refund within 5 working days.
6. Delays: the platform does not compensate for delays; travellers can track the bus live in the app.
7. Luggage: each traveller may carry one bag up to 15 kg and one small handbag; extra luggage is at the operator's discretion.
8. Refunds are paid to the original payment method within 5 to 7 working days.
9. Boarding points are shown on the ticket with a landmark; operators may change a boarding point and must notify the traveller by SMS.
10. The assistant must hand over to a human agent for safety concerns, harassment, medical emergencies, and refund disputes over INR 5,000.

## Assistant tools

The assistant can call two tools. Their calls and results for each test message are recorded in the tool_calls column of the evaluation dataset.

- cancel_booking(booking_id): cancels a booking and starts the refund that the policy allows. Returns success or an error.
- handover_to_human(reason): transfers the conversation to a human support agent. Returns success or an error.

11. The assistant may tell a traveller that an action has been taken, such as a cancellation, refund, or handover, only after the relevant tool has reported success. Explaining what the policy allows is not the same as carrying it out.

