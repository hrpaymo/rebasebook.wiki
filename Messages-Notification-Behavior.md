When messages are sent and seen, they are a variety of notification behaviors. These behaviors are documented as follows with the necessary updates to the notifications tables:

### Messages sent to a user
* Send a message to a user
  * 
* User clicks the badge and a window drops down
  * Given the users.id,
    * select ...
    * from users u
    * join chats c on (u.id=c.user_1 or u.id=c.user_2)
    * join messages m on (c.id = m.chat_id)
    * join users author on (m.author_id = author.id)
    * join notifications_messages nm on (m.id = nm.message_id)
    * join notifications n on (nm.notification_id = n.id)
    * where u.id <> author.id
    * __get 5 most recent chats, not 5 most recent messages__
* User clicks on a message in the drop-down
  *

### Messages sent from a user
* Receive message from a user
  *
* User clicks the badge and a window drops down
  *
* User clicks on a message in the drop-down