# Architecture Documentation

## High-Level Architecture

dSIPRouter is a multi-tier SIP service provider platform that transforms Kamailio into an enterprise-ready SIP routing solution. The architecture follows a layered approach with clear separation of concerns.

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              External Clients                               │
│  SIP Clients  │  WebRTC Browsers  │  MS Teams  │  PBX Systems  │  Carriers │
└─────┬───────────────┬───────────────────┬──────────────┬──────────────┬─────┘
      │               │                   │              │              │
┌─────▼─────────────────────────────────────────────────────────────────▼─────┐
│                            Load Balancer / Nginx                             │
│                     (HTTP/HTTPS + SIP Load Balancing)                       │
└─────┬─────────────────────────────────────────────────────────────────┬─────┘
      │                                                                 │
┌─────▼─────────────────────────────────────────────────────────────────▼─────┐
│                              dSIPRouter Core                                │
│  ┌─────────────────────────┐    ┌──────────────────────────────────────┐   │
│  │    Web GUI (Flask)      │    │         Kamailio SIP Router          │   │
│  │  ┌─────────────────┐    │    │  ┌────────────────────────────────┐  │   │
│  │  │   REST API      │    │◄──►│  │     SIP Message Processing     │  │   │
│  │  │   - Carriers    │    │    │  │     - Registration            │  │   │
│  │  │   - Gateways    │    │    │  │     - Routing Rules           │  │   │
│  │  │   - Users       │    │    │  │     - Authentication          │  │   │
│  │  └─────────────────┘    │    │  │     - Load Balancing          │  │   │
│  │  ┌─────────────────┐    │    │  └────────────────────────────────┘  │   │
│  │  │   Web Interface │    │    │  ┌────────────────────────────────┐  │   │
│  │  │   - Dashboard   │    │    │  │        Protocol Modules        │  │   │
│  │  │   - Configuration │  │    │  │  - SIP/2.0                    │  │   │
│  │  │   - Monitoring  │    │    │  │  - WebRTC Gateway             │  │   │
│  │  └─────────────────┘    │    │  │  - Teams Direct Routing       │  │   │
│  └─────────────────────────┘    │  └────────────────────────────────┘  │   │
└──────────┬─────────────────────────────────┬────────────────────────────────┘
           │                                 │
┌──────────▼─────────────────┐   ┌────────────▼────────────────────────────────┐
│     Data Layer             │   │           Media Layer                       │
│  ┌─────────────────────┐   │   │  ┌─────────────────────────────────────┐   │
│  │   MySQL Database    │   │   │  │            RTPEngine                │   │
│  │   - Kamailio DB     │   │   │  │  - Media Relay/Proxy               │   │
│  │   - User Tables     │   │   │  │  - RTP/RTCP Processing             │   │
│  │   - Routing Rules   │   │   │  │  - WebRTC ↔ RTP Transcoding      │   │
│  │   - Gateway Config  │   │   │  │  - Recording Capabilities          │   │
│  └─────────────────────┘   │   │  └─────────────────────────────────────┘   │
│  ┌─────────────────────┐   │   │  ┌─────────────────────────────────────┐   │
│  │   Configuration     │   │   │  │          DNS Services               │   │
│  │   Files & Logs      │   │   │  │  - dnsmasq Integration             │   │
│  └─────────────────────┘   │   │  │  - SIP Domain Resolution           │   │
└────────────────────────────┘   │  └─────────────────────────────────────┘   │
                                 └─────────────────────────────────────────────┘
```

## Module Breakdown & Boundaries

### 1. Presentation Layer - Flask Web GUI (`/gui/`)

**Primary Responsibilities:**
- Web-based configuration interface
- REST API for programmatic access  
- User authentication and session management
- Dashboard and monitoring views

**Key Components:**
- `dsiprouter.py` - Main Flask application
- `modules/` - Feature-specific modules (API, domains, etc.)
- `templates/` - Jinja2 HTML templates
- `static/` - CSS, JavaScript, images

**Boundaries:**
- **Inbound**: HTTP/HTTPS requests from users and API clients
- **Outbound**: Database queries, Kamailio management commands

### 2. SIP Processing Layer - Kamailio (`/kamailio/`)

**Primary Responsibilities:**
- SIP message routing and processing
- Authentication and authorization
- Protocol translation (SIP ↔ WebRTC)
- Load balancing and failover

**Key Components:**
- `configs/kamailio.cfg` - Main routing configuration
- `configs/tls.cfg` - TLS/security configuration
- `modules/` - Custom Kamailio modules
- Platform-specific configurations per OS

**Boundaries:**
- **Inbound**: SIP traffic from clients, carriers, PBX systems
- **Outbound**: Database queries, RTPEngine commands, downstream SIP traffic

### 3. Data Layer (`/mysql/`, Database Integration)

**Primary Responsibilities:**
- Persistent storage of routing rules
- User and gateway configuration
- Call detail records (CDRs)
- System configuration state

**Key Tables (from SQL schemas):**
- `dr_gateways` - SIP gateways/carriers
- `dr_rules` - Routing rules and policies  
- `subscriber` - User accounts and authentication
- `uacreg` - User agent registration tracking

**Boundaries:**
- **Inbound**: Queries from Flask GUI and Kamailio
- **Outbound**: Data persistence, backup/restore operations

### 4. Media Processing Layer - RTPEngine (`/rtpengine/`)

**Primary Responsibilities:**
- RTP/RTCP media relay and proxying
- WebRTC ↔ traditional RTP translation
- Media recording capabilities
- NAT traversal assistance

**Boundaries:**
- **Inbound**: Media streams from SIP endpoints
- **Outbound**: Relayed media streams, recording files

## Data Flow Patterns

### SIP Call Flow
```
1. SIP Client → Kamailio (SIP INVITE)
2. Kamailio → Database (Route lookup)
3. Kamailio → RTPEngine (Media session setup)  
4. Kamailio → Destination Gateway (Forward INVITE)
5. RTPEngine ↔ Client & Gateway (Media relay)
```

### Configuration Management Flow
```
1. Admin → Web GUI (Configuration change)
2. Web GUI → Database (Update configuration)
3. Web GUI → Kamailio (Reload command via MI interface)
4. Kamailio → Database (Load new configuration)
```

### WebRTC Call Flow
```
1. WebRTC Client → Kamailio (WebSocket SIP)
2. Kamailio → RTPEngine (WebRTC-to-RTP setup)
3. Kamailio → SIP Gateway (Traditional SIP)
4. RTPEngine (WebRTC ↔ RTP media bridging)
```

## Kamailio Integration Points

### 1. Database Integration
- **Kamailio DB Module**: Direct database access for routing decisions
- **Shared Tables**: Common schema between GUI and Kamailio
- **Real-time Updates**: MI (Management Interface) for live config reload

### 2. SIP Processing Modules
- **Dispatcher Module**: Load balancing to multiple gateways
- **UAC Registration**: Automatic carrier registration
- **Authentication**: Database-backed credential verification
- **Permissions**: IP and user-based access control

### 3. Protocol Handling
- **WebSocket Module**: WebRTC client support
- **TLS Module**: Secure SIP transport
- **NAT Traversal**: Integration with RTPEngine for media

### 4. Management Interface
- **MI Commands**: Real-time control from web GUI
- **Statistics**: Performance metrics and monitoring
- **Debugging**: Log integration and troubleshooting

## Configuration Strategy

### Multi-Tier Configuration
1. **Platform Level** (`/dsiprouter/`): OS-specific installation and system integration
2. **Service Level** (`/kamailio/`, `/nginx/`): Service-specific configurations  
3. **Application Level** (`/gui/settings.py`): Application behavior and features
4. **Runtime Level**: Database-stored configuration for dynamic behavior

### Configuration Sources
- **Static Files**: Base configurations for services
- **Database**: Dynamic routing rules and user data
- **Environment Variables**: Deployment-specific settings (Docker)
- **Runtime Parameters**: Web GUI controlled settings

## Known Assumptions & Constraints

### Assumptions
- **Single Kamailio Instance**: Current architecture assumes one primary Kamailio node
- **MySQL Primary**: Database-centric design expects MySQL as primary datastore  
- **Linux Platform**: Installation scripts target Linux distributions only
- **Network Configuration**: Assumes control over DNS and network routing

### Constraints  
- **Database Dependency**: Heavy coupling to database for all routing decisions
- **Service Coordination**: Multiple services must be synchronized for configuration changes
- **Platform Lock-in**: Installation procedures are distribution-specific
- **Single Point of Failure**: Web GUI and Kamailio not designed for high availability

## Tight Coupling Areas & Recommended Abstractions

### Current Tight Coupling
1. **GUI ↔ Database Schema**: Direct SQL queries throughout Flask application
2. **Kamailio ↔ MySQL Tables**: Hard-coded table names in Kamailio configuration
3. **Platform ↔ Installation**: OS-specific installation procedures

### Recommended Abstractions
1. **Database Access Layer**: 
   - Implement repository pattern in Flask GUI
   - Abstract database queries behind service interfaces
   - Enable easier testing and database migration

2. **Configuration Management Service**:
   - Centralized configuration API
   - Versioned configuration changes
   - Rollback capabilities

3. **Service Discovery Layer**:
   - Abstract service endpoints (Kamailio, RTPEngine, etc.)
   - Enable horizontal scaling and high availability
   - Health checking and failover logic

4. **Platform Abstraction**:
   - Container-first deployment strategy  
   - Standardized configuration interfaces
   - Reduced OS-specific dependencies

## Scalability Considerations

### Current Limitations
- **Single Node Design**: No built-in clustering or load balancing
- **Database Bottleneck**: All routing decisions require database queries
- **Synchronous Processing**: Limited asynchronous processing capabilities

### Scaling Strategies  
- **Database Replication**: Read replicas for routing queries
- **Kamailio Clustering**: Multiple Kamailio instances with shared database
- **Microservice Decomposition**: Break monolithic Flask app into focused services
- **Caching Layer**: Redis/Memcached for frequently accessed routing data