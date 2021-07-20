# `Database Scheme`
***
## Users
| Column | Datatype | Details |
| ------ | -------- | ------- |
| id | integer | not null, PK |
| userName | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null, unique |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

***
## Reviews
| Column | Datatype | Details |
| ------ | -------- | ------- |
| id | integer | not null, PK |
| userId | integer | not null, FK |
| spotId | integer | not null, FK |
| review | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

*`userId` references `Users` table

*`spotId` references `Spots` table

***
## Bookings
| Column | Datatype | Details |
| ------ | -------- | ------- |
| id | integer | not null |
| spotId | integer | not null, FK |
| userId | integer | not null, FK |
| startDate | dateonly | not null |
| endDate | dateonly | not null |
| gameSize | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `spotId` references `Spots` table

* `userId` references `Users` table

***
## Spots
| Column | Datatype | Details |
| ------ | -------- | ------- |
| id | integer | not null, PK |
| userId | integer | not null, FK |
| address | string | not null, unique |
| city | string | not null, unique |
| state | string | not null |
| country | string | not null |
| lat | decimal | not null |
| lng | decimal | not null |
| name | string | not null, unique |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `Users` table

***
## Images
| Column | Datatype | Details |
| ------ | -------- | ------- |
| id | integer | not null |
| spotId | integer | not null, FK |
| url | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `spotId` references `Spots` Table


