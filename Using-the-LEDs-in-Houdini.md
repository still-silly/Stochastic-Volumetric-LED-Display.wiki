# Houdini
`TODO: Complete`

### Sample example for sending positions
```python
import socket

# Get current frame
frame = int(hou.frame())

if not hasattr(hou.session, "udp_socket"):
    print("Opening UDP socket...")
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    hou.session.udp_socket = sock
else:
    sock = hou.session.udp_socket

geo = hou.pwd().geometry()
server_addr = ("127.0.0.1", 5001)

for pt in geo.points():
    pt_num = pt.number()
    color = pt.attribValue("Cd") or (0.0, 0.0, 0.0)
    r = int(color[0] * 255)
    g = int(color[1] * 255)
    b = int(color[2] * 255)

    # Send always on every 100th frame
    if frame % 100 == 0:
        msg = f"{pt_num}|{r}|{g}|{b}"
        sock.sendto(msg.encode(), server_addr)

    # Send only if entered/exited this frame
    entered = pt.attribValue("just_entered") or 0
    exited = pt.attribValue("just_exited") or 0

    if entered:
        msg = f"{pt_num}|{r}|{g}|{b}"
        sock.sendto(msg.encode(), server_addr)

    if exited:
        msg = f"E{pt_num}"
        sock.sendto(msg.encode(), server_addr)
```