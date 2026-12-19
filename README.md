# Computer Networks Lab

Python socket-programming exercises covering TCP, UDP, DNS lookup, and TCP file transfer.

## Repository contents

| File | Description |
|---|---|
| `First_program_server.py` | TCP server that receives a domain name and returns its resolved IPv4 addresses. |
| `First_program_client.py` | TCP client that sends a domain name to the DNS-style server. |
| `DNS_server.py` | DNS lookup server using Python's `socket.gethostbyname_ex()`. |
| `DNS_client.py` | Client for the DNS lookup server. |
| `TCP-server.py` | TCP file receiver. Saves incoming files in `received_files/`. |
| `TCP-client.py` | Sends a selected local file to the TCP file receiver. |
| `UDP_server.py` | UDP server that receives messages and sends an acknowledgement. |
| `UDP_client.py` | UDP client for sending messages and receiving server replies. |

## Requirements

- Python 3.8 or later
- No third-party packages are required. All programs use Python's standard library.

Check Python:

```bash
python --version
```

## Run the programs

Open two terminals in the repository folder. Start the server first, then start its matching client in the second terminal.

### 1. TCP domain lookup

Terminal 1:

```bash
python First_program_server.py
```

Terminal 2:

```bash
python First_program_client.py
```

Enter a domain such as `example.com` when prompted. The server resolves it and returns the IPv4 addresses.

### 2. DNS client and server

Terminal 1:

```bash
python DNS_server.py
```

Terminal 2:

```bash
python DNS_client.py
```

### 3. TCP file transfer

Terminal 1:

```bash
python TCP-server.py
```

Terminal 2:

```bash
python TCP-client.py
```

When prompted, enter the full path of a file on the client computer. The server stores the received file in the `received_files/` directory.

### 4. UDP messaging

Terminal 1:

```bash
python UDP_server.py
```

Terminal 2:

```bash
python UDP_client.py
```

Enter messages in the client terminal. Type `exit` to stop the client and server.

## Network configuration

The examples use loopback address `127.0.0.1`, so the client and server are expected to run on the same computer.

For communication between two computers on the same network:

1. Change the client host value to the server computer's private IPv4 address.
2. Keep the client and server port numbers matched.
3. Allow the required port through the server computer's firewall.
4. Do not expose these educational servers directly to the public internet.

The TCP file-transfer server listens on `0.0.0.0:5001`, which accepts connections through available network interfaces. Use it only on a trusted network. For real applications, add authentication, transfer-size limits, safer file naming, and encrypted transport.

## Screenshots

Place lab execution screenshots in the `screenshots/` directory. Use descriptive names such as:

- `dns-lookup.png`
- `tcp-client-server.png`
- `tcp-file-transfer.png`
- `udp-messaging.png`

Once the image files are committed, embed them here with relative Markdown paths, for example:

```md
![DNS lookup demonstration](screenshots/dns-lookup.png)
```

## Notes

- Run the server before its client. Otherwise, the client may report that the connection was refused.
- The DNS examples rely on the computer's configured DNS resolver and an active network connection.
- These scripts are intended for learning basic socket communication, not production deployment.

## Lab execution screenshots

### UDP messaging
![UDP client and server messaging](screenshots/udp-messaging.webp)

### TCP file transfer
![TCP file transfer completed successfully](screenshots/tcp-file-transfer.webp)

### TCP domain lookup
![TCP client and server domain lookup](screenshots/tcp-domain-lookup.webp)

### DNS lookup
![DNS client and server lookup output](screenshots/dns-lookup.webp)
