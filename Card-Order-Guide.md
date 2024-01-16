## Steps

1. Create an individual user user

```
POST v1/users
```

Required fields:

```
{
  email
  type
  firstName
  lastName
  countryCode
  city
  address
  postalCode
  birthDate
  phone
  isUsResident
  isPoliticalExposed
}
```

2. Create account

```
POST v1/accounts
```

Required fields:

```
{
  userId
  currencyCode
  kyc
}
```

3. Receive the webhook `ACCOUNT_CREATED`. It won't be ready for use until then.

4. Order card

```
POST v1/cards
```

Required fields:

```
{
  userId
  accountId
  cardType
  firstName
  lastName
  passphrase
  currencyCode
  kyc
}
```

5. After card order you will receive an sms with part of pan. You have to combine sms data and pan received from api to send last 6 digits to activate endpoint.

```
PATCH v1/cards/:id/activate
```

Required fields:

```
{
  panLast6digits
}
```
