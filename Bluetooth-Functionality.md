```mermaid
sequenceDiagram
participant p as Payload Drone
participant d as Deployment Module

p->>d: PAIR VIA<br>Bluetooth
d->>p: Accepts CONNECTION

loop During Rocket Launch
p->>d: Makes a BT request
alt request is STATUS
d->>p: STATUS Response
else request is DEPLOY
d->>d: Start Deployment
d->>p: DEPLOYING Response
end
end

```