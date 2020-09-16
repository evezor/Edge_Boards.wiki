* heart rate: how often heartbeat is sent
* heart pulse: when zorg saw the last heartbeat

map.json:
` board: "heart": {"rate":1}` (and maybe something about how long zorg will wait till pulling the plug.)

Zorg sends the rate to the Edge and initializes heart.time:
```
maps_send_board():
if 'heartbeat' in mad_map:
    # this looks a lot like a parameter
    message = bytes([mad_map['heart']['rate']])
    self.ocan.send("NWK", can_id, "HEART_RATE", message)
```
Edge starts its heart:
```
elif beer.header=='HEART_RATE':
    self.heart = {
      'rate': list(beer.message)[0],
      'time': time.time(),
```
Edge sends heartbeats to zorg:
```
if self.heart['time'] <= time.time():
    beer = self.ocan.send( "NWK", self.can_id, header="HEARTBEAT" )
    self.heart['time'] = time.time() + self.heart['rate']
```

Zorg logs heartbeats:
```
       def pulse_log(can_id):
           # logs the heartbeat from the board
           ...
            self.mapo[board_name]['heart']['pulse'] = time.time()
```
Zorg checks for missing:
```
def ck_hearts():
if board['heart']['pulse'] < time.time() - 2:  # Bad magic!
     send_falt()
     self.system_state = FAULT
```

All the Edges call their driver.halt()
```
if beer.channel == "FAULT":
    self.driver.halt()
```