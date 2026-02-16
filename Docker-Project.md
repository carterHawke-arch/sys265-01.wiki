## iPerf3 Docker Setup

iPerf3 is a tool for active measurements of the maximum achievable bandwidth on IP networks. It supports tuning of various parameters related to timing, buffers and protocols (TCP, UDP, SCTP with IPv4 and IPv6). For each test it reports the bandwidth, loss, and other parameters

2 containers:
- iperf3-server - listening on port 5201
- iperf3-client - testing container

```
mkdir -p iperf-network
cd iperf-network

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  iperf-server:
    image: networkstatic/iperf3:latest
    container_name: iperf3-server
    restart: unless-stopped
    command: -s
    ports:
      - "5201:5201"
    networks:
      - iperf-network

  iperf-client:
    image: networkstatic/iperf3:latest
    container_name: iperf3-client
    restart: "no"
    networks:
      - iperf-network
    entrypoint: ["/bin/sh", "-c", "tail -f /dev/null"]

networks:
  iperf-network:
    driver: bridge
EOF
```
Start and verify the containers
```
docker-compose up -d
docker-compose -ps
```
TCP Bandwidth Test
```
docker exec iperf3-client iperf3 -c iperf3-server
```
Output:

<img width="614" height="645" alt="image" src="https://github.com/user-attachments/assets/a8ac48ca-05f3-4bb4-8729-b419b797719a" />

Total transfer: 25.3 GB in 10 seconds

Average speed: 21.7 Gigabits per second

## Client Accessable

Download iperf3 on wks01

https://files.budman.pw/?file=iperf3.1.3_64.zip

extract to C:\iperf3\

```
cd C:\iperf3
.\iperf3.exe -c 10.0.5.12 -p 5201
```

