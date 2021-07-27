![RollBound Express Schema](https://user-images.githubusercontent.com/35717793/127067975-41bac456-12d6-45df-a0fd-b81e2d2d88ec.png)

[//]: <> (Need to add joins table relationships in the backend routes for characters joining campaigns)

## Backend Routes
### authentication / authorization
> - `POST /api/auth/signup` - Registers a new user
> - `POST /api/auth/login` - Logs in a user
> - `GET /api/auth` - Authenticates a user
> - `GET /api/auth/unauthorized` - Returns unauthorized JSON
> - `GET /api/auth/logout` - Logs the user out

### users
> - `GET /api/users` - Returns a list of all of the registered users
> - `GET /api/users/int:id` - Returns a specific user

### campaigns
> - `GET /api/campaigns` - Returns a list of all of the campaigns that are active
> - `GET /api/users/int:id/campaigns` - Grabs all of the campaigns associated to a specific user
> - `GET /api/users/int:id/campaigns/int:id` - Grabs a specific campaign associated to a specific user
> - `POST /api/users/int:id/campaigns/newCampaign` - Creates a new campaign tied to a specific user
> - `PUT /api/users/int:id/campaigns/int:id` - Updates information on a specific campaign associated to a specific user
> - `DELETE /api/users/int:id/campaigns/int:id` - Destroys a specific campaign associated to a specific user

### characters
> - `GET /api/users/int:id/characters` - Grabs all of the characters associated to a specific user
> - `GET /api/users/int:id/characters/int:id` - Grabs a specific character associated to a specific user
> - `POST /api/users/int:id/characters/newCharacter` - Creates a new character tied to a specific user
> - `PUT /api/users/int:id/characters/int:id` - Updates information on a specific character associated to a specific user
> - `DELETE /api/users/int:id/characters/int:id` - Destroys a specific character associated to a specific user