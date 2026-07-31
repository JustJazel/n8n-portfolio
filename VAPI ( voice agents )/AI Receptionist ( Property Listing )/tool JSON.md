Tool Name: cancel_booking
Description: Cancel an existing property viewing booking and make the listing available again. Use when a caller wants to cancel or change their booked viewing
JSON: {
  "type": "object",
  "properties": {
    "propertyId": {
      "description": "The Property ID of the booking to cancel, e.g. 'P-105'. Ask the caller which property their booking was for if they don't know the ID.",
      "type": "string"
    }
  },
  "required": [
    "propertyId"
  ]
}


Tool Name: book_viewing
Description: Book a property viewing for the caller once they've chosen a specific property and time. Only call this after confirming the property and time with the caller.
JSON: {
  "type": "object",
  "properties": {
    "address": {
      "description": "The property address, e.g. '7 Bondi Rd, Bondi'.",
      "type": "string"
    },
    "callerName": {
      "description": "The caller's full name.",
      "type": "string"
    },
    "propertyId": {
      "description": "The Property ID of the listing being booked, e.g. 'P-105'. Get this from the check_availability result.",
      "type": "string"
    },
    "callerEmail": {
      "description": "The caller's email address, for the confirmation email. Ask for this if not provided.",
      "type": "string"
    },
    "callerPhone": {
      "description": "The caller's phone number.",
      "type": "string"
    },
    "viewingDateTime": {
      "description": "The requested viewing date and time in ISO 8601 format, e.g. '2026-08-05T14:00:00+10:00'. Convert whatever the caller says into this format.",
      "type": "string"
    }
  },
  "required": [
    "propertyId",
    "address",
    "callerName",
    "callerEmail",
    "viewingDateTime"
  ]
}


Tool Name: check_availability
Description: Check which rental properties are currently available, optionally filtered by suburb and/or number of bedrooms.
JSON: {
  "type": "object",
  "properties": {
    "suburb": {
      "description": "The suburb the caller is interested in, e.g. 'Bondi' or 'Newtown'. Leave blank if not specified.",
      "type": "string"
    },
    "bedrooms": {
      "description": "Number of bedrooms the caller wants. Leave blank if not specified.",
      "type": "number"
    }
  },
  "required": []
}