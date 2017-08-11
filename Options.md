# Available options

By default, all of the options are disabled.

## messages.unthreaded

Useful when your messages don't have a rigid structure (Twitter for example).

Message objects will not have to specify a thread (and it will be ignored if
specified). Will make us (among other things) ignore all `thread.*` actions,
even if you specify them as implemented

## messages.no_title

Forums, for example, allow you to specify a Title for your messages, while
Wordpress comments don't have one. Having this option will allow us to show
or hide the Title field for agents replying.

## private_messages.no_title

Same as above, but for private messages.

## threads.no_content

Some applications are threaded, but their threads are only there to provide
structure, without having extra data. Forums are an example of this, while
blogs are the opposite - the thread (post) contains content and comments are
messages sent as a reply.

What will change:

- the only fields parsed for thread objects will be `id` and `title`.
- only the `threads.show` and `threads.list` will actions will be valid for
  threads, all others will be ignored.

