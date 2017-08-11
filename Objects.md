# SDK objects

Currently the SDK defines 4 types of objects:

  - [[Messages]]: publicly available messages exchanged between any number of users. Examples: blog comments, forum posts.
  - [[PrivateMessages]]: messages between 2 or more users that cannot be seen by others. Examples: direct messages on Twitter.
  - [[Threads]]: provide a way to structure the messages. Examples: blog posts, forum threads. Not mandatory (eg. Twitter).
  - [[Users]]: every other object type must have an author. This is the only object type that has no actions available.

