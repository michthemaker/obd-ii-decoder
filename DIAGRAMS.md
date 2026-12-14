Silk side                          C / BlueZ side
─────────────────────────────────────────────────────────────

1. Discover / get MAC
   (optional, can hard-code it)

2. Create RFCOMM socket
   ─────────────────────►  socket(AF_BLUETOOTH, SOCK_STREAM, BTPROTO_RFCOMM)

3. Fill sockaddr_rc
   (family + bdaddr + channel)

4. Connect
   ─────────────────────►  connect(sock, &addr, sizeof(addr))

5. Send AT command
   (e.g. "01 01\r" or "03\r")
   ─────────────────────►  write(sock, buffer, len)

6. Read the response line
   ─────────────────────►  read(sock, buffer, size)
                           (you get the one text/hex line)

7. Close
   ─────────────────────►  close(sock)
