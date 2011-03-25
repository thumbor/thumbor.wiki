Configuring thumbor is divided between run-time configuration and the Server arguments.

## thumbor Server Configuration

Running thumbor Server is as easy as typing "thumbor" (considering you went through the proper [[Installing]] procedures).

The Server application takes some parameters that will help you tailor the thumbor Server to your needs. If you want to find out what the thumbor Server arguments are, just type:

```bash
thumbor --help
```

### -i or --ip

The address that Tornado will listen for incoming request. It defaults to 0.0.0.0 (listening on all adresses).

### -p or --port

The port that Tornado will listen for incoming request. It defaults to 8888.

### -c or --conf

The full path for the configuration file for this server.