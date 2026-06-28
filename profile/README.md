# eegfaktura
Public repository providing all information required to run your own `eegfaktura` instance.

`eegfaktura` is an open source project initiated by [Verein zur Förderung von Erneuerbaren Energiegemeinschaften](https://vfeeg.org) to provide a free management and invoicing system for Energiegemeinschaften (EEG; lit. "energy community"). All components are licensed under AGPL-3.0.

📖 **Developer & maintainer documentation:** https://eegfaktura.github.io/eegfaktura-docs/ — architecture, services, auth and operations.

```mermaid
flowchart TD
    web[eegfaktura-web] --> backend[eegfaktura-backend]
    web --> energystore[eegfaktura-energystore]
    web --> filestore[eegfaktura-filestore]
    web --> billing[eegfaktura-billing]

    admin[eegfaktura-admin] --> adminbackend[eegfaktura-admin-backend]

    web -. auth .-> keycloak[eegfaktura-keycloak]
    admin -. auth .-> keycloak

    backend --> db[(PostgreSQL)]
    billing --> db
    adminbackend --> db
    eda[eegfaktura-eda-xp] --> db
    filestore --> fs[(file storage)]

    backend --> mqtt@{ shape: lean-l, label: "mqttbroker" }
    energystore --> mqtt
    eda --> mqtt

    click web "https://github.com/eegfaktura/eegfaktura-web" "Open eegfaktura-web repo"
    click admin "https://github.com/eegfaktura/eegfaktura-admin" "Open eegfaktura-admin repo"
    click adminbackend "https://github.com/eegfaktura/eegfaktura-admin-backend" "Open eegfaktura-admin-backend repo"
    click backend "https://github.com/eegfaktura/eegfaktura-backend" "Open eegfaktura-backend repo"
    click filestore "https://github.com/eegfaktura/eegfaktura-filestore" "Open eegfaktura-filestore repo"
    click eda "https://github.com/eegfaktura/eegfaktura-eda-xp" "Open eegfaktura-eda-xp repo"
    click energystore "https://github.com/eegfaktura/eegfaktura-energystore" "Open eegfaktura-energystore repo"
    click billing "https://github.com/eegfaktura/eegfaktura-billing" "Open eegfaktura-billing repo"
    click keycloak "https://github.com/eegfaktura/eegfaktura-keycloak" "Open eegfaktura-keycloak repo"
```
