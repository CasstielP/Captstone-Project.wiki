## Database Schema

![image](https://user-images.githubusercontent.com/106496513/203389525-776eadee-3e61-47a0-9b7c-a87303033b43.png)



## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user


### Videos
`GET /api/videos`
* Returns the information for all videos

`POST /api/videos/`
* upload a new video

`GET /api/videos/:videoId`
* Returns the information for one video

`PUT /api/characters/:videoId`
* Edits the information for one video

`DELETE /api/characters/:videoId`
* Deletes a video



### Comments
`GET /api/comments/videos/:videoId`
* Returns all comments of a video

`POST /api/comments/videos/:videoId`
* create a new comments

`GET /api/comments/:userId`
* Returns the comments made from one user

`PUT /api/comments/:commentId`
* Edits the information for one comment

`DELETE /api/comments/:commentId`
* Deletes a comment 




