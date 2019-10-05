# Configure raspberry pi static ip

On raspberry, do:

1. On raspberry pi, go to connections topdown menu (top right) and click `Edit Connections`
2. Add a wire network connection
3. In IPv6 tab -> set method to `Ignore`
4. In IPv4 tab -> set method to `Manual`
5. Set Address -> 192.168.5.XXX (e.g. 200)
6. Set Netmask -> 24
7. Set Gateway -> 192.168.5.1
8. Set DNS Server to -> 192.168.5.1

On main computer, do:

1. Go to connections topdown menu (top right) and click `Edit Connections`
2. Add a wire network connection (If using switch, don't define new connection, use the switch connection)
3. In IPv4 tab -> set method to `Manual`
4. Set Address -> 192.168.5.XXX  (e.g. 201) -> different from raspberry pi
5. Set Netmask -> 24
6. Leave Gateway and DNS server empty

Note: You only need to configure the main computer once, no matter how many raspberries and devices you have on the network.

You can now ssh from main to raspberry using standard ssh command: 

`ssh raspi@192.168.5.200`

Note: if you want to be able to communicate to the raspi through ROS. Go into the enviroment (suction_env.sh) and set the variable ROS_MASTER_URI to be the right IP of the computer. 
Once done, you can ssh to the raspi, launch any node, and read the published topics from the computer.