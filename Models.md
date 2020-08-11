
<!-- 1. Post

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId  | String    | unique id for the post |
|author | Pointer to User | the author of the post|
|image | File	|image that user posts|
|Text |	String |	the content of a post|
|commentsCount|	Number|	number of comments that has been posted to an image|
|community| Pointer to Community| the community this post will be visible in|
|likesCount|	Number|	number of likes for the post|
|createdAt|	DateTime|	date when post is created (default field)|
|updatedAt|	DateTime|	date when post is last updated (default field)| -->
1. User

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId     | String    | unique id for the user post |
|Username | String	|a screenName |
|Name | String	| actual name of the user|
|image | File	|profile pic of the user|
|postsCount|	Number|	number of posts submitted by a user|
|createdAt|	DateTime|	date when user is created (default field)|
|updatedAt|	DateTime|	date when user is last updated (default field)|

2. Community

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId     | String    | unique id for the user post |
|name | File	|a unique name of the community |
|image | File	|profile pic of the community|
|creater |	Pointer to User | the person who created the post|
|postsCount|	Number|	number of posts in the community|
|createdAt|	DateTime|	date when community is created (default field)|
|updatedAt|	DateTime|	date when community is last updated (default field)|

3. Event

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId     | String    | unique id for the user post |
|creator |Pointer to User | the user who created the event|
|image | File	|event poster|
|title  |	Pointer to User | the user who likes a post|
|address | GeoPoint |the address of the Match|
|community| Pointer to Community| the community in which the user is posting in|
|createdAt|	DateTime| date when the user likes a post|

4. Attendance (User - event)

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId     | String    | unique id for the user post |
|user |	Pointer to User | the person who created the post|
|event |	Pointer to Event| Comments to a post|
|attendStatus | Boolean |whether attending or not attending|
|likeStatus | Boolean | whether likes or not| 
|createdAt|	DateTime|	date when the first interaction is created (default field)|
|updatedAt|	DateTime|	date when comment is last updated (default) field)|

5. Subscription (user - community)

| Property | Type     | Description |
| -------- | -------- | -------- |
|objectId     | String    | unique id for the user post |
|user |	Pointer to User | the user who follows a community|
|community |Pointer to Community | A community that the user is following|
|followStatus | Boolean | whether follows or not| 
|eventAttend |Number | number of events in attended from this community|
|interactionCount |Number | number of times the user checks, clicks on an event in the community, or create an event in the community|
|createdAt|	DateTime|	date when the user follows a community|