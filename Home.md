Welcome to the time-management-api wiki!

## API

### POST `/user`

Usage: Sign up

Body

```json
{
  "username": "user1",
  "password": "password"
}
```

### POST `/token`

Usage: create token

Body

```json
{
  "username": "user1",
  "password": "password"
}
```

Pass it in HTTP Header `Authorization: $token`

### GET `/user`

Usage: return user id

> Need token

### POST `/card`

Usage: create a new card

```json
{
  "cardContent": "practice everyday",
  "cardType": 0
}
```

> Need Token