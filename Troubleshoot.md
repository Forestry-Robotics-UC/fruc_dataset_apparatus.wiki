## Can't establish a SSH connection to Udoo Bolt.
First check if you are connected to the hotspot created by the udoo bolt:

`nmcli con show`

If the bolt connection is not in green try to connect:
`nmcli con up bolt`

If you are connected and still can't SSH try to ping the connection:

`ping 10.42.0.1`

If you **can ping**, you probably lack the permissions or have a typo in your command.

If you **can't ping** check your ip:

`ip a`

Try again to ping replacing the last digit of your ip with a 1 (by default the ip of the bolt ends with a 1) and try to ping again and then SSH.