A **channel** is a data structure that holds [values](value) in a first-in-first-out manner. Each [filter](filter) has an in-channel and an out-channel.

Channels also transport the three top-level [namespaces](namespace), and the [context](context). Finally, a channel may be *terminated*, after which no more values may be pushed (but existing values may still be popped, and the namespaces and context are unaffected).

Finally, channels can be stored *inside* a namespace, and are then called variables.

Under the hood, channels are fifo queues. Because filters tend to operate in parallel, channels are thread-safe. This can also speed up the language in some cases. Termination is implemented by pushing a special terminator value onto the queue.
