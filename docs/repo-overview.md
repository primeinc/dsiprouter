# Repository Overview

## Project Summary

**dSIPRouter** is a SIP service provider platform built on top of Kamailio that enables SIP trunking, hosted PBX services, Microsoft Teams Direct Routing, and WebRTC proxy functionality.

## License

- **License**: Apache License 2.0
- **Default Branch**: main (currently on feature branch)

## Tech Stack Analysis

### Primary Languages & Frameworks

| Technology | Usage | Location |
|------------|-------|----------|
| **Python** | Web UI, Core Logic | `/gui/` - Flask-based web application |
| **Shell Scripts** | Installation, Configuration | `/dsiprouter/`, `/testing/` |
| **Kamailio Config** | SIP routing configuration | `/kamailio/configs/` |
| **SQL** | Database schemas | `/testing/sql/` |
| **Docker** | Containerization | `docker-compose.yml`, `/docker/` |

### Package Managers & Dependencies

#### Python Dependencies (`gui/requirements.txt`)
- **Flask 2.2.0** - Web framework
- **SQLAlchemy 2.0** - Database ORM
- **PyMySQL** - MySQL connector
- **cryptography** - Security/encryption
- **Twilio** - SMS/voice integration
- **docker** - Container management

#### Documentation (`docs/requirements.txt`)
- **Sphinx** - Documentation generation
- **sphinx-rtd-theme** - ReadTheDocs theme

### Runtime Services & Integration Points

#### Databases
- **MySQL 5.7** - Primary database (Kamailio data)
- **PostgreSQL** - Alternative database support (psycopg2)

#### SIP Infrastructure
- **Kamailio** - Core SIP proxy/router
- **RTPEngine** - Media relay (directory: `/rtpengine/`)
- **DNS/DNSMASQ** - DNS services (directory: `/dnsmasq/`)

#### Web Services
- **Nginx** - Web server/reverse proxy (directory: `/nginx/`)
- **bjoern** - WSGI HTTP server

#### Integration Points
- **Microsoft Teams Direct Routing** - SBC functionality
- **WebRTC** - Browser-based SIP clients  
- **LDAP** - Authentication (python-ldap)
- **ACME/Let's Encrypt** - TLS certificate management

## File Structure Overview

```
dsiprouter/
├── README.md                 # Project documentation
├── LICENSE                   # Apache 2.0 license
├── docker-compose.yml        # Container orchestration
├── dsiprouter.sh            # Main installation script
├── docs/                    # Sphinx documentation
│   ├── requirements.txt     # Docs dependencies
│   └── source/             # Documentation source
├── gui/                     # Flask web application
│   ├── dsiprouter.py       # Main web app
│   ├── requirements.txt    # Python dependencies
│   ├── modules/            # Application modules
│   ├── templates/          # Jinja2 templates
│   └── static/            # Static assets
├── kamailio/               # Kamailio configuration
│   ├── configs/            # Config files (.cfg)
│   └── modules/           # Custom modules
├── dsiprouter/             # Platform-specific install
│   ├── ubuntu/            # Ubuntu installation
│   ├── debian/            # Debian installation
│   ├── centos/            # CentOS installation
│   └── ...               # Other distros
├── testing/                # Test scripts and SQL
│   ├── *.sh              # Test scripts
│   └── sql/              # Database schemas
├── docker/                 # Docker configurations
├── nginx/                  # Nginx configurations
├── mysql/                  # MySQL configurations
└── rtpengine/             # RTPEngine configurations
```

## Component Architecture Map

```
┌─────────────────────────────────────────────────────────────┐
│                        dSIPRouter Platform                  │
├─────────────────────────────────────────────────────────────┤
│  Web GUI (Flask)     │  CLI Tools      │  Configuration     │
│  - User Interface    │  - dsiprouter.sh│  - Platform setup  │
│  - API endpoints     │  - Test scripts │  - Service configs │
├─────────────────────────────────────────────────────────────┤
│                    SIP Processing Layer                     │
│  Kamailio (SIP Proxy/Router)                               │
│  - SIP routing logic                                        │
│  - Authentication                                           │
│  - Load balancing                                          │
├─────────────────────────────────────────────────────────────┤
│  Media Layer         │  Storage Layer   │  External APIs    │
│  - RTPEngine         │  - MySQL/PgSQL   │  - Twilio        │
│  - WebRTC            │  - Configuration │  - MS Teams      │
│                      │    persistence   │  - ACME/LetsEnc  │
└─────────────────────────────────────────────────────────────┘
```

## Key Insights

### Strengths
- **Multi-platform support** - Extensive Linux distribution coverage
- **Container-ready** - Docker composition for easy deployment
- **Standards-compliant** - Built on proven SIP infrastructure (Kamailio)
- **Flexible deployment** - Supports various use cases (trunking, hosted PBX, Teams)

### Technology Maturity
- **Stable dependencies** - Uses mature technologies (Flask, Kamailio, MySQL)
- **Active maintenance** - Recent updates in dependency versions
- **Enterprise features** - LDAP integration, TLS/security focus

### Deployment Considerations
- **Database-centric** - Heavy reliance on MySQL for configuration and routing data
- **Multi-service architecture** - Requires coordination of Kamailio, web UI, and media components
- **Platform-specific installation** - Different install procedures per Linux distribution

## Release & Versioning Status

- **No Git tags detected** - Versioning appears to be managed outside of Git tags
- **Branch structure** - Development on feature branches
- **Changelog available** - `CHANGELOG.md` provides version history

## Dependencies Summary

**Total Python packages**: 36 (including docs)
**Critical security dependencies**: cryptography, pyOpenSSL, python-ldap
**Integration dependencies**: docker, twilio, mysqlclient, psycopg2
**Development stack**: Well-established with mature libraries