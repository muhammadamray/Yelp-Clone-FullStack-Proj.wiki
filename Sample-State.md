```json

{
  "entities": {
    "users": {
      "101": {
        "id": 101,
        "username": "JohnDoe42",
        "email": "john.doe@example.com"
      },
      "102": {
        "id": 102,
        "username": "AliceSmith123",
        "email": "alice.smith@example.com"
      },
      "103": {
        "id": 103,
        "username": "BobJohnson99",
        "email": "bob.johnson@example.com"
      }
    },
    "businesses": {
      "201": {
        "id": 201,
        "name": "TastyEats",
        "city": "New York",
        "state": "NY",
        "zipCode": "10005",
        "priceRange": "$$$",
        "phoneNumber": "1-800-123-4567",
        "category": "Gourmet",
        "reviewRating": 4.7
      },
      "202": {
        "id": 202,
        "name": "SushiGalaxy",
        "city": "Los Angeles",
        "state": "CA",
        "zipCode": "90012",
        "priceRange": "$$$",
        "phoneNumber": "2-555-555-5555",
        "category": "Japanese",
        "reviewRating": 4.9
      }
    },
    "reviews": {
      "301": {
        "id": 301,
        "rating": 4.5,
        "body": "Exquisite cuisine!",
        "userId": 101,
        "businessId": 201
      },
      "302": {
        "id": 302,
        "rating": 4.8,
        "body": "Sushi perfection!",
        "userId": 102,
        "businessId": 202
      }
    }
  },
  "session": { "currentUserId": 101 },
  "ui": { "loading": false, "modal": false },
  "errors": {
    "login": ["Incorrect credentials. Please try again."],
    "reviewForm": ["Review can not be empty."]
  }
}