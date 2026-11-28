RSA-AES HYBRID CRYPTOGRAPHY SIMULATION
Usability test pack
=====================================================

WHAT THIS IS
A small Python program that shows how a client and a server share a secret
key (using RSA) and then exchange encrypted messages (using AES). Both parts
run on your own computer. Nothing is sent over the Internet.

FILES IN THIS FOLDER
  server.py   the server program
  client.py   the client program
  README.txt  this file

STEP 1 - INSTALL (one time only)
  1. Install Python 3 from https://www.python.org/downloads/
     (on Windows, tick "Add Python to PATH" during installation).
  2. Open a terminal (Windows: search for "PowerShell") and type:
         pip install pycryptodome
  3. Optional: install Wireshark from https://www.wireshark.org/ if you want
     to look at the network traffic (Task 6 below).

STEP 2 - OPEN TWO TERMINALS IN THIS FOLDER
  Open two terminal windows and go to this folder in both, for example:
         cd C:\path\to\this\folder

STEP 3 - DO THE TASKS (in this order)
  Task 1. In terminal 1 type:     python server.py
          Wait until it says "Waiting for client....."
  Task 2. In terminal 2 type:     python client.py
          Both windows now show the keys being exchanged. Wait until the
          client says:   Enter message for server:
  Task 3. Type any short message in the client window and press Enter.
          Read what appears in BOTH windows.
  Task 4. Send a second message.
  Task 5. Type   end   in the client window to finish. Check that both
          programs stop.
  Task 6. (Optional) With Wireshark open on the loopback adapter and the
          filter  tcp.port == 5000, repeat Tasks 1-5 and look at the packets.
          Start the capture BEFORE you run client.py.

IF SOMETHING GOES WRONG
  - "ModuleNotFoundError: No module named 'Crypto'"  ->  run:  pip install pycryptodome
  - "Address already in use"  ->  close any old server window and try again.
  - Always start the SERVER first, then the CLIENT.

AFTER THE TASKS
  Please answer the short questionnaire you were given. There are no right or
  wrong answers. We are testing the system, not you.
