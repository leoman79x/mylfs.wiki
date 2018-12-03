After the system boots, the display manager is started.

The display manager is responsible for starting a graphical display (X, Wayland, etc) and showing a login prompt. This is called a 'greeter.' The greeter may have features such as accessibility options (keyboard, screen reader, etc), and a menu to control the network/wifi connection, and a menu to power the computer off, or put it to sleep.

The greeter allows the user to authenticate with PAM, then calls a 'session manager' to start a 'session' upon successful authentication.