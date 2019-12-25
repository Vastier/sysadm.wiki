I couldn't find instructions on how to do this. Here is a quick how to:

1: Download docker for windows

2: Run CMD as administrator and paste this:

docker pull diginc/pi\-hole

3: Create the following 3 folders in Documents:

pi\-hole\-config

pi\-hole\-config/dnsmasq.d

pi\-hole\-config/pihole

4: Run CMD as administrator and paste the following while replacing the username, password \(can be anything\) and static ip address with your host pc's:

docker run \-d \-\-name pihole \-p 53:53/tcp \-p 53:53/udp \-p 80:80 \-p 443:443 \-v "/c/Users/james/Documents/pi\-hole\-config/pihole/:/etc/pihole/" \-v "/c/Users/james/Documents/pi\-hole\-config/dnsmasq.d/:/etc/dnsmasq.d/" \-e ServerIP="[192.168.0.170](https://192.168.0.170)"  \-e WEBPASSWORD=admin  \-\-restart=unless\-stopped diginc/pi\-hole:latest

5: The ip address will be YOUR\_IP/admin

example: 192.168.0.170/admin

Troubleshooting:

If you get port errors you need to find out what is using these ports and change them

If the windows system is using port 80 i recommend following these instructions: [https://www.mikeplate.com/2011/11/06/stop\-http\-sys\-from\-listening\-on\-port\-80\-in\-windows/](https://www.mikeplate.com/2011/11/06/stop-http-sys-from-listening-on-port-80-in-windows/)

Sources: [https://hub.docker.com/r/diginc/pi\-hole/](https://hub.docker.com/r/diginc/pi-hole/)

[https://github.com/diginc/docker\-pi\-hole/issues/260](https://github.com/diginc/docker-pi-hole/issues/260)

Please let me know if there are any errors

note: i had to use an external dns on the host pc as pihole needs to resolve the names of the blocklists on startup.

edit: added password in docker run script

edit2: admin cmd specified and dns note added

[Source Here](https://www.reddit.com/r/pihole/comments/8kuxqw/installing_the_pihole_docker_container_on_windows/)