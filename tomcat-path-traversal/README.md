# Can you rescue the Beatles?

This docker stack deploys a tomcat server with a certain vulnerability on port 8080 and a mysql server on an internal bridge network.

By only going through the public facing Tomcat server, can you exfiltrate the preloaded rows of PII in the internal database?

# How to launch

Run `docker compose up -d` inside this directory.

Go to `http://localhost:8080/logreader` to get started

Note: this binds to `0.0.0.0` by default.

# How to tear down

Run `docker compose down` inside this directory. 

It has no volumes so nothing should persist.

You can re-launch the stack to restore it to initial settings.
