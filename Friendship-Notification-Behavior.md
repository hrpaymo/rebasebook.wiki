Friendships have 4 states: requested, accepted, blocked and ignored. These states will be different depending on the requestor and the requestee. These are the notification behaviors based on those states and the user who created vs. received the request:

### Requests made to a user
* Request made
  * Given the user id, insert into notifications table and get the created id.
  * Given the notification.id and the users_friendships.id (for request), insert into notifications_friendships
* User clicks the notification badge and a window drops down
  * Given the user id, join users_friendships.user_id_to = notifications.user_id join notifications.id = notifications_friendships.notification_id and mark all seen as true where users_friendships.state is not block or ignore.
  * Send 5 most recent notifications to socket where users_friendships.state is not block or ignore
  * Clear badge
* User accepts a friendship request
  * No-Op
* User blocks or ignores a friendship request
  * No-Op

### Requests made from a user
* User clicks the notification badge and a window drops down - user sees accepted requests
  * Given the user id, join users_friendships.user_id_from = notifications.user_id join notifications.id = notifications_friendships.notification_id and mark all seen as true
  * Send 5 most recent notifications to socket
  * Clear badge

