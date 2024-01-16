# Flow to order virtual individual card

## Steps

1. Create an individual user user

```
POST v1/users
```

Required fields:

```
{
  email
  shouldPassKyc
  type
  firstName
  lastName
  address
  countryCode
  city
  street
  postalCode
  birthDate
  phone
  isUsResident
  isPoliticalExposed
  documentType
  documentNumber
  issuedDocumentBy
}
```

2. Pass user kyc

```
GET /v1/users/:id/kyc-link
```

Returns link to pass kyc for user.

3. Create account. After `USER_KYC_UPDATED` event came

```
POST v1/accounts
```

Required fields:

```
{
  userId
  currencyCode
  forCardBin
  kyc
}
```

Note: `forCardBin` should be `PERSONAL` for individual

4. Receive the webhook `ACCOUNT_CREATED`. It won't be ready for use until then.

5. Order card

```
POST v1/cards
```

Required fields:

```
{
  userId
  accountId
  cardType
  binType
  firstName
  lastName
  currencyCode
  kyc
}
```

Note: `binType` should be `PERSONAL` for individual cards

6. After card order you will receive an sms with part of pan. You have to combine sms data and pan received from api to send last 6 digits to activate endpoint.

```
PATCH v1/cards/:id/activate
```

Required fields:

```
{
  panLast6digits
}
```
