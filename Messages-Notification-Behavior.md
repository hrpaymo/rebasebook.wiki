When messages are sent and seen, they are a variety of notification behaviors. These behaviors are documented as follows with the necessary updates to the notifications tables:

### Messages sent to a user
* Send a message to a user
  * Given friend's user.id and a message.id
  * Begin transaction
    * select id from notifications n join notifications_messages nm on (n.id=nm.notification_id);
    * if empty set
      * insert into notifications (user_id) values (user.id) returning notifications.id;
      * insert into notifications_messages (notification_id, message_id) values notifications.id, message.id
    * else
      * update notifications_messages set message_id = message.id where notifications_messages.notification_id = id;
  * End transaction
* User clicks the badge and a window drops down
  * Given the users.id
  * Begin transaction
    * select author.first_name, author.last_name, author.username, author.id, m.text, m.created_at, n.id
    * from users u
    * join chats c on (u.id=c.user_1 or u.id=c.user_2)
    * join messages m on (c.id = m.chat_id)
    * join users author on (m.author_id = author.id)
    * join notifications_messages nm on (m.id = nm.message_id)
    * join notifications n on (nm.notification_id = n.id)
    * where u.id <> author.id
    * order by m.created_at
    * limit 5;
    * update notifications set seen=true where notifications.id in (n.id set);
  * End transaction
  * Update badge value to 0
* User clicks on a message in the drop-down
  * Given the message.id
    * update notifications_messages set read=true where notifications_messages.message_id = message.id

### Messages sent from a user
* Send message from a user
  * No-Op
* User clicks the badge and a window drops down
  * No-Op
* User clicks on a message in the drop-down
  * No-Op