```json
{
  "entities": {
    "users": {
      "101": {
        "id": 101,
        "username": "JohnDoe",
        "email": "john.doe@example.com"
      },
      "102": {
        "id": 102,
        "username": "AliceSmith",
        "email": "alice.smith@example.com"
      },
      "103": {
        "id": 103,
        "username": "BobJohnson",
        "email": "bob.johnson@example.com"
      }
    },
    "businesses": {
      "201": {
        "id": 201,
        "name": "Tasty Bites",
        "city": "New York",
        "state": "NY",
        "zipCode": "10001",
        "priceRange": "$$",
        "phoneNumber": "1-###-###-####",
        "category": "Italian",
        "reviewRating": 4
      },
      "202": {
        "id": 202,
        "name": "Sushi Heaven",
        "city": "Los Angeles",
        "state": "CA",
        "zipCode": "90001",
        "priceRange": "$$$",
        "phoneNumber": "2-###-###-####",
        "category": "Japanese",
        "reviewRating": 5
      }
    },
    "reviews": {
      "301": {
        "id": 301,
        "rating": 4,
        "body": "Delicious pasta!",
        "userId": 101,
        "businessId": 201
      },
      "302": {
        "id": 302,
        "rating": 5,
        "body": "Amazing sushi!",
        "userId": 102,
        "businessId": 202
      }
    }
  },
  "session": { "currentUserId": 101 },
  "ui": { "loading": false, "modal": false },
  "errors": {
    "login": [],
    "reviewForm": []
  }
}