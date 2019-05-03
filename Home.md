## IoThon operator documentation

To run your own mobile network you will be assigned your own EPC (Evolved Packet Core). The information that comes with it includes the **public IP address** and **login credentials** as well as your assigned **network code (5x)**. You'll also need a virtual machine with a public IP provided by the organisers to receive the network traffic.

Getting started:

1. [Write a SIM card](https://github.com/iothon/operator/wiki/Writing-your-own-SIM-cards)
2. Log in to the EPC via SSH with the provided credentials
3. [Add the SIM to the EPC database](https://github.com/iothon/operator/wiki/Adding-SIM-to-the-database)

Once you have your SIM written and added to the database, you can continue to the next step of the network setup. The IoT traffic is encapsulated into an IP-over-UDP-over-IP tunnel, whose termination point is the virtual machine.

In the [tunneling](https://github.com/iothon/docker-compose-mqtt-influxdb-grafana/blob/master/tunnelling/Networking.md) instructions the **FOU_LOCAL_IP** is the IP of your virtual machine and **FOU_REMOTE_IP** is the EPC public IP.