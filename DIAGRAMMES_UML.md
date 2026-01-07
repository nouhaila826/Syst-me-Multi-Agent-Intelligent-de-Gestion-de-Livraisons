# 📊 DIAGRAMMES UML - Delivery AI System

---

## 1️⃣ DIAGRAMME DE CAS D'UTILISATION (Use Case Diagram)

### Vue Générale

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌────────────┐              ┌──────────────────┐             │
│  │   CLIENT   │              │   DELIVERY AI    │             │
│  └────────────┘              │     SYSTEM       │             │
│        │                      └──────────────────┘             │
│        │                              │                        │
│        ├──────────────┬───────────────┼───────────────┐        │
│        │              │               │               │        │
│        ▼              ▼               ▼               ▼        │
│    [1] Créer      [2] Tracker    [3] Noter      [4] S'inscrire│
│      Commande    Livraison      Livraison        Compte      │
│        │              │               │               │        │
│        │              └───────────────┴───────────────┘        │
│        │                                                       │
│  ┌────────────┐                                               │
│  │  DRIVER    │                                               │
│  │(Conducteur)│                                               │
│  └────────────┘                                               │
│        │                                                       │
│        ├──────────────┬─────────────────┬────────────────┐   │
│        │              │                 │                │   │
│        ▼              ▼                 ▼                ▼   │
│    [5] Accepter  [6] Voir Route   [7] Mettre à jour  [8]    │
│    Commande     Optimisée        Position GPS    Charger     │
│        │              │                 │              │   │
│        └──────────────┴─────────────────┴──────────────┘   │
│                                                               │
│  ┌────────────┐                                              │
│  │   ADMIN    │                                              │
│  └────────────┘                                              │
│        │                                                      │
│        ├──────────────┬──────────────────┬─────────────┐     │
│        │              │                  │             │     │
│        ▼              ▼                  ▼             ▼     │
│    [9] Gérer      [10] Voir       [11] Gérer      [12]      │
│    Conducteurs   Analytics      Entrepôts      Facturation   │
│        │              │                  │             │     │
│        └──────────────┴──────────────────┴─────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────────┘
```

### Cas d'Utilisation Détaillés

#### **CLIENT (4 cas)**

| # | Cas d'Utilisation | Description | Acteurs |
|---|---|---|---|
| **1** | Créer Commande | Client saisit adresse pickup/delivery | Client, System |
| **2** | Tracker Livraison | Client suit la livraison en temps réel | Client, Tracking Agent |
| **3** | Noter Livraison | Client évalue le service post-livraison | Client, Rating System |
| **4** | S'inscrire Compte | Nouveau client crée un compte | Client, Auth System |

#### **DRIVER (4 cas)**

| # | Cas d'Utilisation | Description | Acteurs |
|---|---|---|---|
| **5** | Accepter Commande | Conducteur accepte/refuse assignation | Driver, Assignment Agent |
| **6** | Voir Route Optimisée | Affichage route TSP optimisée | Driver, Routing Agent |
| **7** | Mettre à jour Position | GPS update toutes les 10s | Driver, Tracking Agent |
| **8** | Charger Véhicule | Marquer items comme chargés | Driver, Inventory |

#### **ADMIN (4 cas)**

| # | Cas d'Utilisation | Description | Acteurs |
|---|---|---|---|
| **9** | Gérer Conducteurs | CRUD conducteurs & validation | Admin, Driver Manager |
| **10** | Voir Analytics | Statistiques performance globale | Admin, Analytics Engine |
| **11** | Gérer Entrepôts | Gestion stocks & capacités | Admin, Warehouse Manager |
| **12** | Facturation | Génération factures & rapports | Admin, Billing System |

---

## 2️⃣ DIAGRAMME DE CLASSES (Class Diagram)

### Architecture des Classes Principales

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          DOMAIN MODELS                                   │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│      Order           │
├──────────────────────┤
│ - id: str            │
│ - client_id: str     │
│ - pickup_address: str│
│ - delivery_address:str
│ - pickup_city: str   │
│ - delivery_city: str │
│ - status: str        │
│ - driver_id: str     │
│ - created_at: date   │
│ - weight: float      │
│ - type: str          │
│ - priority: str      │
│ - price: float       │
│ - rating: float      │
├──────────────────────┤
│ + create()           │
│ + update_status()    │
│ + get_eta()          │
│ + rate()             │
└──────────────────────┘
        △
        │ 1..* assigned_to
        │
        │ assigned
        │
        ▼
┌──────────────────────────┐
│      Driver              │
├──────────────────────────┤
│ - id: str                │
│ - name: str              │
│ - email: str             │
│ - phone: str             │
│ - vehicle_type: str      │
│ - vehicle_capacity: float│
│ - assigned_city: str     │
│ - current_location: Coord│
│ - status: str            │
│ - current_orders: List   │
│ - rating: float          │
│ - total_deliveries: int  │
│ - specialties: List      │
├──────────────────────────┤
│ + accept_order()         │
│ + update_location()      │
│ + get_current_load()     │
│ + get_performance()      │
│ + can_deliver(order)     │
└──────────────────────────┘
        △
        │ drives
        │
        ▼
┌──────────────────────────┐
│      Vehicle             │
├──────────────────────────┤
│ - id: str                │
│ - type: str              │
│ - capacity: float        │
│ - fuel_level: float      │
│ - license_plate: str     │
│ - status: str            │
│ - last_maintenance: date │
├──────────────────────────┤
│ + update_fuel()          │
│ + schedule_maintenance() │
│ + check_capacity()       │
└──────────────────────────┘


┌────────────────────────────────────────────────┐
│            SERVICE LAYER                       │
└────────────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│   SmartAssignmentService                │
├─────────────────────────────────────────┤
│ - weather_cache: Dict                   │
│ - llm: LLM                              │
│ - assignment_agent: Agent               │
├─────────────────────────────────────────┤
│ + analyze_candidates(order): List       │
│ + score_driver(driver, order): float    │
│ + assign_order(order): Assignment       │
│ + get_weather_conditions(city): Dict    │
│ + check_specialties_match(): bool       │
└─────────────────────────────────────────┘
         │ uses
         │
         ▼
┌─────────────────────────────────────────┐
│  MultiPackageOptimizer                  │
├─────────────────────────────────────────┤
│ - fuel_cost_per_km: float               │
│ - time_cost_per_minute: float           │
├─────────────────────────────────────────┤
│ + optimize_multi_delivery_route():Route │
│ + _optimize_tsp(points): List           │
│ + _nearest_neighbor(points): List       │
│ + _two_opt_improvement(route): Route    │
│ + _calculate_route_metrics(): Metrics   │
└─────────────────────────────────────────┘
         │ uses
         │
         ▼
┌─────────────────────────────────────────┐
│   RealTimeRoutingService                │
├─────────────────────────────────────────┤
│ - gps_updates: Dict                     │
│ - route_cache: Dict                     │
├─────────────────────────────────────────┤
│ + update_driver_location(driver, pos)   │
│ + calculate_dynamic_eta(order): time    │
│ + get_realtime_routes(): Dict           │
│ + detect_anomalies(driver): Anomalies   │
└─────────────────────────────────────────┘
         │ uses
         │
         ▼
┌─────────────────────────────────────────┐
│   AgentService (CrewAI)                 │
├─────────────────────────────────────────┤
│ - agents: List[Agent]                   │
│ - crew: Crew                            │
│ - llm: LLM                              │
├─────────────────────────────────────────┤
│ + initialize_agents()                   │
│ + execute_crew_task(task): Result       │
│ + get_agent_status(): Dict              │
│ + coordinate_agents(): void             │
└─────────────────────────────────────────┘


┌────────────────────────────────────────────────┐
│            AGENT LAYER (13 Agents)             │
└────────────────────────────────────────────────┘

┌────────────────────────────┐
│      Agent (Abstract)      │
├────────────────────────────┤
│ # role: str                │
│ # goal: str                │
│ # backstory: str           │
│ # tools: List[Tool]        │
│ # llm: LLM                 │
│ # memory: Memory           │
├────────────────────────────┤
│ + execute(task): Result    │
│ + communicate(msg): void   │
│ + use_tool(tool): Output   │
└────────────────────────────┘
        △
        │ extends
        │
    ┌───┴────────────────────────────────┐
    │                                    │
    ▼                                    ▼
┌──────────────────────────┐  ┌─────────────────────────┐
│ IntraCityAgent           │  │ InterCityAgent          │
├──────────────────────────┤  ├─────────────────────────┤
│ city: str                │  │ cities: List[str]       │
│ scope: "local"           │  │ scope: "regional"       │
├──────────────────────────┤  ├─────────────────────────┤
│ + optimize_local_routes()│  │ + optimize_long_routes()│
└──────────────────────────┘  └─────────────────────────┘
    △                          △
    │ extends                  │ extends
    │                          │
    ├─ SmartRoutingAgent      ├─ LongDistanceRoutingAg
    ├─ CoordinatorAgent       ├─ CustomsClearanceAg
    ├─ ClientServiceAgent     ├─ WarehouseCoordinatorAg
    ├─ CourierMgmtAgent       ├─ TransportCoordinatorAg
    ├─ PricingAgent           ├─ LogisticsHubAgent
    └─ TrackingMonitoringAg   ├─ InterCityPricingAg
                              └─ InterCityClientServiceAg


┌────────────────────────────────────────────────┐
│            STORAGE LAYER                       │
└────────────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│   StorageInterface (Abstract)            │
├─────────────────────────────────────────┤
│ + create(collection, data): void        │
│ + read(collection, id): Dict            │
│ + update(collection, id, data): void    │
│ + delete(collection, id): void          │
│ + list(collection, filter): List        │
│ + aggregate(collection, pipeline): List │
└─────────────────────────────────────────┘
        △
        │ implements
        │
    ┌───┴─────────────────────────┐
    │                             │
    ▼                             ▼
┌──────────────────┐      ┌──────────────────┐
│ MongoDBStorage   │      │ InMemoryStorage  │
├──────────────────┤      ├──────────────────┤
│ - client         │      │ - data_dict      │
│ - db             │      │ - indexes        │
├──────────────────┤      ├──────────────────┤
│ + connect()      │      │ + init_data()    │
│ + close()        │      │ + clear()        │
└──────────────────┘      └──────────────────┘
```

### Relations Entre Classes

```
Order      1──*──  Driver (assigned_to)
          
Order      *──1──  Route  (part_of)

Driver     1──1──  Vehicle (drives)

Route      *──1──  Optimizer (optimized_by)

Order      1──*──  Agent (processed_by)

Agent      1──*──  Tool (has_access_to)
```

---

## 3️⃣ DIAGRAMME D'ACTIVITÉ (Activity Diagram)

### Flux Principal: Création et Livraison d'une Commande

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ ACTIVITY DIAGRAM: Complete Order Lifecycle                       │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│    START                                                                │
│      ▼                                                                  │
│   ┌──────────────────┐                                                 │
│   │ CLIENT SUBMITS   │                                                 │
│   │ ORDER REQUEST    │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────────────┐                                         │
│   │ INPUT VALIDATION         │                                         │
│   │ - Address format         │                                         │
│   │ - Weight & dimensions    │                                         │
│   │ - City availability      │                                         │
│   └────────┬─────────────────┘                                         │
│            ▼                                                            │
│   ◇─────────────────────────◇  Order Valid?                           │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO                                      │
│╱           │                  ╲                                        │
│            ▼                   ▼                                        │
│   ┌──────────────────┐    ┌──────────────────┐                        │
│   │ PRICING AGENT    │    │ REJECT & NOTIFY  │                        │
│   │ Calculates price │    │ CLIENT           │                        │
│   └────────┬─────────┘    └────────┬─────────┘                        │
│            ▼                       ▼                                    │
│   ┌──────────────────┐    ┌──────────────────┐                        │
│   │ SEND QUOTE       │    │ END (Failure)    │                        │
│   │ TO CLIENT        │    └──────────────────┘                        │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ◇─────────────────────────◇  Client Accepts?                        │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO → END                                │
│╱           │                  ╲                                        │
│            ▼                                                            │
│   ┌──────────────────────────┐                                         │
│   │ SMART ASSIGNMENT AGENT   │                                         │
│   │ - Analyze all drivers    │                                         │
│   │ - Score candidates       │                                         │
│   │ - Get weather conditions │                                         │
│   │ - Check specialties      │                                         │
│   └────────┬─────────────────┘                                         │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ COORDINATOR AGENT│                                                 │
│   │ - Validate choice│                                                 │
│   │ - Check balance  │                                                 │
│   │ - Avoid overload │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ◇─────────────────────────◇  Assignment OK?                         │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO (retry)                              │
│╱           │                  ╲───────────────┐                        │
│            ▼                                  ▼                        │
│   ┌──────────────────┐                ┌──────────────────┐             │
│   │ ROUTING AGENT    │                │ TRY NEXT DRIVER  │             │
│   │ - Generate route │                └────────┬─────────┘             │
│   │ - Apply TSP      │                         │                       │
│   │ - Optimize       │     ┌───────────────────┘                       │
│   └────────┬─────────┘     │                                           │
│            ▼               │                                           │
│   ┌──────────────────┐     │                                           │
│   │ UPDATE ROUTE     │────┘                                            │
│   │ Add to driver    │                                                 │
│   │ queue            │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ CLIENT SERVICE   │                                                 │
│   │ - Notify client  │                                                 │
│   │ - Send ETA       │                                                 │
│   │ - Driver details │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ SEND NOTIFICATION│                                                 │
│   │ TO DRIVER        │                                                 │
│   │ (New assignment) │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ DRIVER REVIEWS   │                                                 │
│   │ ORDER            │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ◇─────────────────────────◇  Driver Accepts?                        │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO (reassign)                           │
│╱           │                  ╲───────┐                                │
│            ▼                           │                               │
│   ┌──────────────────┐                │                               │
│   │ TRACKING AGENT   │                │                               │
│   │ START GPS TRACK  │                │                               │
│   │ every 10 seconds │     ┌──────────┘                               │
│   └────────┬─────────┘     │                                           │
│            ▼               │                                           │
│   ╔════════════════════════════╗                                       │
│   ║ REAL-TIME DELIVERY PHASE  ║                                       │
│   ╠════════════════════════════╣                                       │
│   ║ Loop: Update GPS location ║                                       │
│   ║ ├─ Check anomalies         ║                                       │
│   ║ ├─ Broadcast to client     ║                                       │
│   ║ ├─ Calc dynamic ETA        ║                                       │
│   ║ └─ Set update interval: 10s║                                       │
│   ╚────────┬───────────────────╝                                       │
│            ▼                                                            │
│   ◇─────────────────────────◇  Pickup Reached?                        │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO                                      │
│╱           │                  ╲───────┐                                │
│            ▼                           │                               │
│   ┌──────────────────┐                │                               │
│   │ UPDATE ORDER     │                │                               │
│   │ status →         │     ┌──────────┘                               │
│   │ "picked_up"      │     │                                           │
│   └────────┬─────────┘     │                                           │
│            ▼               │                                           │
│   ┌──────────────────────┐ │                                           │
│   │ CONTINUE TRACKING    │─┘                                           │
│   │ (same loop)          │                                             │
│   └────────┬─────────────┘                                             │
│            ▼                                                            │
│   ◇─────────────────────────◇  Delivery Point Reached?                │
│  ╱         │                ╲                                          │
│ ╱          │ YES             ╲ NO                                      │
│╱           │                  ╲───────┐                                │
│            ▼                           │                               │
│   ┌──────────────────┐                │                               │
│   │ MARK DELIVERED   │     ┌──────────┘                               │
│   │ Update status    │     │                                           │
│   │ to "delivered"   │     │                                           │
│   └────────┬─────────┘     │                                           │
│            ▼               │                                           │
│   ┌──────────────────────┐─┘                                           │
│   │ TRACKING AGENT       │                                             │
│   │ STOP GPS TRACKING    │                                             │
│   └────────┬─────────────┘                                             │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ CLIENT SERVICE   │                                                 │
│   │ - Notify         │                                                 │
│   │   completed      │                                                 │
│   │ - Send rating    │                                                 │
│   │   link           │                                                 │
│   │ - Send feedback  │                                                 │
│   │   form           │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ CLIENT RATES     │                                                 │
│   │ DELIVERY         │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│   ┌──────────────────┐                                                 │
│   │ UPDATE METRICS   │                                                 │
│   │ - Driver rating  │                                                 │
│   │ - Route stats    │                                                 │
│   │ - Performance    │                                                 │
│   └────────┬─────────┘                                                 │
│            ▼                                                            │
│         ┌─────┐                                                         │
│         │ END │                                                         │
│         └─────┘                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Sous-Diagrammes Détaillés

#### **A. Smart Assignment Activity**

```
┌─────────────────────────────────────────────────┐
│ GET ALL AVAILABLE DRIVERS IN CITY                │
│ (Same city as pickup/delivery)                   │
└────────────┬────────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────────┐
│ FOR EACH CANDIDATE DRIVER:                       │
│ │                                                │
│ ├─ Check vehicle capacity vs order weight       │
│ │  └─► PASS/FAIL                                │
│ │                                                │
│ ├─ Check specialty match                        │
│ │  (express, fragile, heavy, standard)          │
│ │  └─► SCORE: 0.8-1.0                           │
│ │                                                │
│ ├─ Get weather conditions for city              │
│ │  └─► Impact on route (rainy: +15%, stormy: +30%)
│ │                                                │
│ ├─ Check current load & status                  │
│ │  └─► Available capacity ratio                 │
│ │                                                │
│ ├─ Get historical performance                   │
│ │  (rating, completion rate, speed)             │
│ │  └─► SCORE: 0-5.0                             │
│ │                                                │
│ └─ Calculate TOTAL SCORE                        │
│    = (capacity × 0.15) +                        │
│      (specialty × 0.20) +                       │
│      (load_balance × 0.25) +                    │
│      (performance × 0.40)                       │
└────────────┬────────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────────┐
│ RANK CANDIDATES BY SCORE                        │
│ Return TOP 3                                     │
└─────────────────────────────────────────────────┘
```

#### **B. TSP Route Optimization Activity**

```
┌────────────────────────────────────────────┐
│ INPUT: Driver location + List of orders    │
└────────┬─────────────────────────────────┬─┘
         │                                 │
    Create waypoints              Create waypoints
    (pickup locations)            (delivery locations)
         │                                 │
         └────────────┬────────────────────┘
                      ▼
         ┌────────────────────────────┐
         │ APPLY NEAREST NEIGHBOR     │
         │ Algorithm: Greedy approach │
         │ - Start at driver location │
         │ - Go to nearest unvisited  │
         │ - Repeat until all visited │
         │ ► Initial route            │
         └────────┬────────────────────┘
                  ▼
         ┌────────────────────────────┐
         │ APPLY 2-OPT IMPROVEMENT    │
         │ Algorithm: Local search    │
         │ - Try swapping edges       │
         │ - If distance < current    │
         │   then accept new route    │
         │ - Repeat 100 iterations    │
         │ ► Optimized route          │
         └────────┬────────────────────┘
                  ▼
         ┌────────────────────────────┐
         │ VALIDATE CONSTRAINTS       │
         │ - Time windows respected   │
         │ - Capacity not exceeded    │
         │ - Order dependencies       │
         │   (pickup before delivery) │
         │ ► Final route              │
         └────────┬────────────────────┘
                  ▼
         ┌────────────────────────────┐
         │ CALCULATE METRICS          │
         │ - Total distance (km)      │
         │ - Total time (min)         │
         │ - Total cost (MAD)         │
         │ - Efficiency score (0-100) │
         │ ► Return optimized route   │
         └────────────────────────────┘
```

---

## 📊 Résumé des Relations

### Dépendances Principales

```
Frontend (React)
    │
    ├──[REST API]──────────────┐
    │                          │
    └──[WebSocket]─────────────┼────────────────────┐
                               │                    │
                               ▼                    ▼
                         FastAPI Backend      WebSocket Server
                               │                    │
                               └────────┬───────────┘
                                        ▼
                          ┌──────────────────────────┐
                          │  Services Layer          │
                          │ (SmartAssignment, TSP,  │
                          │  RealTimeRouting, etc)  │
                          └────────────┬─────────────┘
                                       ▼
                          ┌──────────────────────────┐
                          │  Agents Layer (13)       │
                          │ (CrewAI Framework)       │
                          └────────────┬─────────────┘
                                       ▼
                          ┌──────────────────────────┐
                          │  Storage Layer           │
                          │ (MongoDB / In-Memory)    │
                          └──────────────────────────┘
```

---

**Ces diagrammes sont prêts pour votre rapport/présentation! 📋**

