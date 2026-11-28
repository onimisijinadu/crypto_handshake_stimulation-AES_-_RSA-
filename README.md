# RSA-AES Hybrid Cryptography Simulation

A final year project (Department of Cyber Security) that shows, step by step, how a client and a server use **RSA** and **AES** together to communicate securely. It runs entirely on your own computer (localhost), so nothing is sent over the Internet.

## What it demonstrates

1. The server creates an RSA-2048 key pair and sends its **public key** to the client.
2. The client creates a random 128-bit **AES session key**, encrypts it with the server's public key (RSA-OAEP with SHA-256), and sends it to the server once.
3. The server recovers the AES key with its **private key**.
4. Every message is then encrypted with **AES-GCM**. The server decrypts it and checks its authentication tag.

Both programs print each step in the terminal, so you can follow the process. You can also watch the traffic in Wireshark and confirm that the messages travel as unreadable ciphertext.

> This is an educational simulation, not a production security tool. It supports one client and one server on localhost and is not a full implementation of TLS.

## Files

| File        | Purpose            |
| ----------- | ------------------ |
| `server.py` | The server program |
| `client.py` | The client program |
| `README.md` | This file          |

## Requirements

- Python 3.10 or later
- The PyCryptodome library
- Wireshark (optional, only to inspect the traffic)

```
pip install pycryptodome
```

If that fails on Windows, use `python -m pip install pycryptodome`.

## How to run

Open **two terminals** in the project folder.

**Terminal 1 (start the server first):**

```
python server.py
```

Wait for `Waiting for client.....`

**Terminal 2:**

```
python client.py
```

When you see `Enter message for server:`, type a message and press Enter. Send at least two messages, then type `end` to finish.

## Tasks for testers

1. Start the server.
2. Start the client and watch the key exchange in both terminals.
3. Send a message and read what both terminals show.
4. Send a second message.
5. Type `end` and check that both programs stop.
6. _(Optional)_ Start Wireshark on the loopback adapter with the filter `tcp.port == 5000` **before** starting the client, repeat steps 1 to 5, and look at the captured packets.

## Troubleshooting

| Problem                                         | Fix                                       |
| ----------------------------------------------- | ----------------------------------------- |
| `ModuleNotFoundError: No module named 'Crypto'` | Run `pip install pycryptodome`            |
| `Address already in use`                        | Close any old server window and try again |
| Nothing happens in the client                   | Make sure the server was started first    |

## Feedback form

After testing, please complete the short questionnaire (about 5 minutes):

(https://docs.google.com/forms/d/e/1FAIpQLSdJ582K5qRRCyQ10V4Q6unhA3bgDy00PWa71_Uc5bLhJGS97A/viewform?usp=dialog)

Your answers are anonymous and are used only for my final year project.

## Author

Abdulmumin Adoza, Department of Cyber Security, Bayero University Kano.
