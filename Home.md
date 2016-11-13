Welcome to the gertbot_app wiki!

Gertbot_app is a small Python application that I use to send commands to the GertBot motor controller attached to a Raspberry Pi.  The motor controller is used to control the brushed motor on a large scale model train.  Commands include: move_a, move_b, status, config, stop, emergency_stop, version, read_error.

Gertbot_app listens for messages on a 'gertbot_queue' from RabbitMQ.

The Trainsite application (on my other page) places the commands onto the 'gertbot_queue'.

Many thanks to Gert van Loo for the excellent GertBot board and related Python software!
