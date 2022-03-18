# Fujiji API Endpoints

## UserController

| Methods | endpoint | Description |
| --- | ----------- | ----------- |
| GET | /user/[id] | getting user data for a particular user id |
| GET | /user/[id]/listings | get all the listings for user with [id] |
| POST | /user/[id] | update user information with [id] |

## AuthController

| Methods | endpoint | Description |
| --- | ----------- | ----------- |
| POST | /auth/signup | create a user account |
| POST | /auth/signin | for user sign-in |
| POST | /auth/signout | signing out user |

## ListingController

| Methods | endpoint | Description | Parameters/Payload |
| --- | ----------- | ----------- |----------- |
| GET | /listing | get all the current ad listings | Query params: `category=`, `priceRange=`, `condition=`|
| GET | /listing/[id] | get a specific listing with [id] | |
| POST | /listing | create a new listing | Form: `title`, `condition`, `category`, `description`, `imageFile`, `price`, `userID`, `location` |
| POST | /listing/[id] | update an existing listing with [id] | |
| DELETE | /listing/[id] | delete an existing listing with [id] | |

## CommentController

| Methods | endpoint | Description | Parameters/Payload |
| --- | ----------- | ----------- |----------- |
| GET | /comment/:listing_id | get all the current comments under a listings with [listing_id] | |
| POST | /comment/:listing_id | create a new comment under the listing with [listing_id] | Payload: `userID`, `comment` |
| PUT | /comment/:comment_id | update an existing comment with [comment_id] | Payload: `userID`, `comment` |
| DELETE | /comment/:comment_id | delete an existing comment with [comment_id] | Payload: `userID` |
