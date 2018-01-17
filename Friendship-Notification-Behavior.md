Friendships have 4 states: requested, accepted, blocked and ignored. These states will be different depending on the requestor and the requestee. These are the notification behaviors based on those states and the user who created vs. received the request:

### Requests made to a user
* Request made
  * Given the requested friend's id (f_id)
  * Begin transaction
    * select n.id, friendships_id from notifications n join notifications_friendships nf on (n.id=nf.notifications_id)
    * if empty set
      * select uf.id uf_id from users_friendships uf where uf.user_id_to=f_id;
      * insert into notifications (user_id) values (user.id) returning id;
      * insert into notifications_friendships (notification_id, friendships_id) values (id, uf_id);
  * End transaction
* User clicks the notification badge and a window drops down
  * Given the user.id of the friend being requested
  * Begin transaction
    * select u.first_name, u.last_name, u.username, u.id users_id, n.id notifications_id
    * from users u
    * join users_friendships uf on (u.id=uf.user_id_to)
    * join notifications_friendships nf on (uf.id=nf.friendships_id)
    * join notifications n on (n.id=nf.notifications_id)
    * where uf.state not in ('block', 'ignore')
    * order by uf.created_at desc
    * limit 5;
    * update notifications set seen=true where notifications in notifications_id;
  * End transaction
  * Set badge value to 0
* User accepts a friendship request
  * No-Op
* User blocks or ignores a friendship request
  * No-Op (__Or should we update the state of the friendship here??__)

### Requests made by a user
* User clicks the notification badge and a window drops down - user sees accepted requests
  * Given the user_id that made the request
  * Begin transaction
    * select notifications.id notifications_id, u_to.first_name, u_to.last_name, u_to.id user_id, u_to.username, uf.state
    * from users u_from
    * join users_friendships uf on (u_from.id=uf.user_id_from)
    * join users u_to on (uf.user_id_to=u_to.id)
    * join notifications_friendships nf on (uf.id=nf.friendships_id)
    * join notifications n on (n.id=nf.notifications_id)
    * where uf.state in ('accepted','pending')
    * order by uf.created_at desc
    * limit 5;
    * update notifications set seen=true where notifications in id;
  * End transaction
  * Set badge value to 0