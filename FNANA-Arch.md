# FNANA (FuelNet Access & Administration) – Architecture & Workflow

**Source:** `Mansfield-Oil/FNANA-FuelNet`. The source repository has no README, so this overview is derived from its code, project files, `appsettings`, SQL project, and CI/CD YAML.

## 1. Purpose

FNANA is the central administration portal ("AnA" = Access & Administration) for Mansfield's FuelNet ecosystem. It manages:

- Customer organizations, users, and invitations, including MOC/internal and legacy-migration invitations.
- Permissions for data objects/groups, navigation items (menus), profiles, and business areas.
- User and permission provisioning into Entinuum, TankData, eFuel, CardData, the OLAP Common DB, and the FuelNet AnA DB.
- Azure AD B2C identity through Microsoft Graph, email notifications, SharePoint "My Docs" groups, Power BI reports, and audit/synchronization reports.

## 2. Solution layout (`FNANA/`)

| Project | Type | Role |
| --- | --- | --- |
| `Mansfield.FN.AnA.WebApp` | ASP.NET Core MVC (`netcoreapp3.1`) | Admin UI; B2C/OpenID login, cookie and SQL session, Data Protection keys in DB; controllers/helpers call DLP API, AzureGraph API, and Producer API. |
| `Service.DLP` | ASP.NET Core Web API (`netcoreapp3.1`, ~208 endpoints) | Core business API; Controller → DAL → SQL (`DLPEntities`, stored procedures). Controllers include User, Organization, Invite, ApplicationDataObject, DataPermission, NavigationItem(+Profile), Setup, MasterData, ExternalMasterData, Notification, Communication, Efuel, Entinuum, TankData, OLAPCommon, and FuelNetAnA. |
| `Service.Manager` | Class library | Service clients used by Web and Consumers to call DLP, the FuelNet WCF service, email (SMTP), and the ServiceBus API. |
| `Service.AzureGraph` | ASP.NET Core Web API | JWT bearer API (`api/v{v}/User`) wrapping Microsoft Graph for B2C user create/update/enable/disable/password reset, custom attributes, and multi-tenant operations. |
| `ServiceBus.Producer` | ASP.NET Core Web API (Swagger) | Publishes JSON messages to Azure Service Bus topics. |
| `ServiceBus.Contracts` | Library | Message DTOs: UserCreated/Updated/Deleted/Migrated/StatusChanged/MasterAccountStatusChanged/Cloned, UserPermissionUpdated, GroupPermissionUpdated, OrganizationPermissionUpdated, OrganizationAutoFlow, OrganizationDataEmailFlow, OLAPCommonNewUser/MigratedUser, and SharePointAccess. |
| `ServiceBus.Consumers` | Windows Service (Generic Host) | About 40 `BackgroundService` workers, one per target system and message type. |
| `Database.DLP` | SQL Server database project | About 72 tables, 220 stored procedures, UDTs, functions, and post-deploy seed scripts. |
| `FNANA_CICD`, `MFA`, `PowerShell Scripts - SharePoint` | Infrastructure/assets | Azure DevOps YAML, MFA email/legacy assets, and SharePoint export script. |

**Solutions:** `AnA.sln` (all), `AnA.AzureGraph.sln`, `AnA.ServiceBus.sln`, `AnA.DataBase.sln`.

**Notable packages:** Azure.Messaging.ServiceBus 7.18, Microsoft.Graph 3.19, AzureADB2C.UI / OpenIdConnect / JwtBearer, IdentityServer4 4.1, EF Core 3.1/5.0, EF6, DistributedSqlServerCache, DataProtection.EFCore, System.ServiceModel (WCF), CsvHelper, Swashbuckle, and Newtonsoft.Json.

## 3. Architecture diagram

```mermaid
flowchart LR
    Admin[Administrator] --> Web[AnA WebApp<br/>ASP.NET Core MVC]
    User[FuelNet user] -->|B2C sign-in| B2C[Azure AD B2C]
    Web <-->|OpenID Connect / cookies| B2C
    Web -->|REST| DLP[Service.DLP<br/>business API]
    Web -->|REST| GraphAPI[Service.AzureGraph]
    GraphAPI -->|Microsoft Graph| MSGraph[Microsoft Graph / B2C]
    Web -->|REST| Producer[ServiceBus.Producer]
    DLP --> DAL[DAL / Service.Manager]
    DAL --> DB[(FuelNet AnA / DLP SQL Server)]
    Web -->|SQL session, cache, Data Protection| DB
    DLP -->|service calls| GraphAPI
    DLP -->|email| SMTP[SMTP]
    Producer -->|JSON messages| Bus[Azure Service Bus topics]
    Bus --> Consumers[ServiceBus.Consumers<br/>BackgroundService workers]
    Consumers -->|provisioning / synchronization| Downstream[Entinuum · TankData · eFuel<br/>CardData · OLAP Common · FuelNet AnA]
    Consumers -->|service calls| Manager[Service.Manager]
    Manager -->|where configured| DLP
    Manager --> WCF[FuelNet WCF service]
    Manager --> SMTP
    Consumers -.->|SharePoint access messages| SharePoint[SharePoint / My Docs]
    Consumers -.->|report and user messages| OLAP[OLAP Common DB]
```

The diagram shows the component relationships described by the source; exact deployment boundaries and some consumer-to-system routes depend on environment configuration.

## 4. Workflow diagrams

### 4.1 User creation or invitation to provisioning

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Web as AnA WebApp
    participant DLP as Service.DLP
    participant DB as FuelNet AnA SQL
    participant Graph as Service.AzureGraph / Microsoft Graph
    participant Mail as Email (SMTP)
    participant Producer as ServiceBus.Producer
    participant Bus as Azure Service Bus
    participant Consumers as ServiceBus.Consumers
    participant Targets as Downstream systems

    Admin->>Web: Create user or issue invitation
    Web->>DLP: Submit user / invitation details
    DLP->>DB: Save organization, user, invitation, permissions
    opt B2C identity operation required
        DLP->>Graph: Create or update B2C user / attributes
        Graph-->>DLP: Identity operation result
    end
    opt Invitation or notification email required
        DLP->>Mail: Send email
    end
    DLP->>Producer: Publish user lifecycle event
    Producer->>Bus: UserCreated / Updated / Migrated / StatusChanged
    Bus->>Consumers: Deliver to configured subscriptions
    Consumers->>Targets: Provision or synchronize user
    DLP-->>Web: Return operation result
    Web-->>Admin: Show result
```

This is a conceptual workflow: the specific event, identity call, and downstream subscription depend on the operation and configuration.

### 4.2 User, group, or organization permission change

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Web as AnA WebApp
    participant DLP as Service.DLP
    participant DB as FuelNet AnA SQL
    participant Producer as ServiceBus.Producer
    participant Bus as data-permissions topic
    participant Consumers as ServiceBus.Consumers
    participant Systems as TankData / eFuel / CardData / OLAP Common

    Admin->>Web: Change user, group, or organization permissions
    Web->>DLP: Submit permission change
    DLP->>DB: Persist permissions and audit/sync state
    DLP->>Producer: Publish permission update
    Producer->>Bus: UserPermissionUpdated / GroupPermissionUpdated / OrganizationPermissionUpdated
    Bus->>Consumers: Deliver to configured subscriptions
    Consumers->>Systems: Synchronize applicable permissions
    DLP-->>Web: Return operation result
    Web-->>Admin: Show result
```

### 4.3 Producer endpoints and topics

The Producer API publishes JSON contract messages. The following topic associations reflect the configured topic names and the documented notification behavior; exact subscription filters are not available in the repository.

```mermaid
flowchart LR
    Caller[Web / service client] --> API[ServiceBus.Producer API]

    API -->|UserCreated / Updated / Deleted / Migrated / StatusChanged / MasterAccountStatusChanged / Cloned| Users[(users topic)]
    API -->|UserPermissionUpdated / GroupPermissionUpdated / OrganizationPermissionUpdated| Permissions[(data-permissions topic)]
    API -->|OrganizationAutoFlow / OrganizationDataNotificationUpdate| Reprocess[(reprocess-autoflow topic)]
    API -->|OrganizationDataEmailFlow / EMailFlow| Email[(email-flow topic)]

    Users --> UserWorkers[User lifecycle consumers]
    Permissions --> PermissionWorkers[Permission consumers]
    Reprocess --> AutoFlowWorkers[FuelNetAnA / auto-flow consumers]
    Email --> EmailWorkers[FuelNetAnA / email-flow consumers]

    Other[OLAPCommonNewUser / OLAPCommonMigratedUser / SharePointAccess] -.-> Unknown[Exact topic association not established]
```

**Scheduling note:** `PublishOrganizationDataNotificationUpdate` uses the `reprocess-autoflow` topic. Delayed delivery is supported through `ScheduledEnqueueTime`.

### 4.4 CI/CD (Azure DevOps, pool Aurora)

```mermaid
flowchart TD
    Change[Branch / commit] --> Pipeline[Azure DevOps pipeline]
    Pipeline --> Pool[Pool: Aurora]
    Pool --> Resolve[Resolve target server and environment]
    Resolve --> Guard{Non-main branch<br/>and server ends in _prod_server?}
    Guard -->|Yes| Fail[Fail validation; do not deploy]
    Guard -->|No| Validate[Continue validation / build / deployment]
    Validate --> App{Selected application}
    App --> AzureGraph[azuregraph]
    App --> Consumer[consumer]
    App --> Database[database]
    App --> DLP[dlp]
    App --> Producer[producer]
    App --> Web[web]
```

The guard blocks non-main branches when the resolved server is a `*_prod_server`. The repository identifies the deployable application areas above; environment-specific deployment details are configured in the pipeline and service connections.

## 5. Consumers – worker matrix

The base `WorkerService<T>` creates a `ServiceBusProcessor(topic, subscription)` with `MaxConcurrentCalls=5` and manual message completion. Per-worker configuration is under `ServiceBusConfig:*Config`.

| Target | Messages handled |
| --- | --- |
| Entinuum | UserCreated, UserUpdated, UserStatusChanged, UserDeleted (Migrated is commented out). |
| TankData | Created, Updated, StatusChanged, Deleted, UserMasterAccountStatusChanged, and user/group/organization PermissionUpdated. |
| EFuel | Created, Updated, StatusChanged, Deleted, and user/group/organization PermissionUpdated. |
| CardData | User/group/organization PermissionUpdated. |
| OLAPCommon | OLAPCommonNewUser and user/group/organization PermissionUpdated. |
| FuelNetAnA | OrganizationAutoFlow, OrganizationDataNotificationUpdate, EMailFlow. |

## 6. Database (FuelNetAnA, SQL Server)

- **Organizations:** `Organization`, `OrganizationDomains`, `OrganizationContact`, `OrganizationAccountManager`, `OrganizationBrandCompanies`, `OrganizationBusinessArea`, `OrganizationAutoFlow`.
- **Users and identity:** `User`, `UserType`, `UserProfiles`, `UserPreference`, `ThemePreference`, `LanguagePreference`, `ContactPreference`, `UserTermsAndPolicies`, `UserSignInAudit`, `B2CRefreshData`, `ImpersonationAudit`.
- **Invitations:** `Invitation`, `InvitationUsers`, `InvitationUserCompany`, `InvitationAccessPermissions`, `InvitationDataPermissions`, `MOCUserInvitation`, `MigrationInvitation` (+ users), `Legacy_to_OrgName`.
- **Data permissions:** `BusinessArea`, `DataSource`, `DataGroups`, `DataGroupDataObjects`, `DataGroupAutoFlow`, `UserDataGroups`, `OrganizationDataObjects`, `UserDataObjects`, `DataObjectSyncQueue`, added/deleted permission audits, `CloneUserPermissions`, and `*_SnapShot` daily snapshots.
- **Navigation and menus:** `NavigationItem` (+ Type/Tags/PropertyKeys), `Profiles`, `ProfileNavigationItems`, `OrganizationNavigationItems`, `UserNavigationItems`, `MenuGroups`, dashboard sections, `UserPageGridPreferences`.
- **Documents and reports:** `MyDocsFolders/Groups/FolderGroups/UserGroups`, `SharePointGroups`, `SharePointSecurityGroups`, `PowerBiReports`, `ReportConfiguration`, `ReportServerConfiguration`.
- **Platform:** `DataProtectionKeys`, `SQLSessions`, `Logs`, `StepResult`, `FuelNetNextGenFeedback`.

Stored-procedure families include per-system create/migrate/delete-user and change-status procedures; `spProcessPermissionsFor*` and `spSync*Permissions`; `spProcess*AutoFlowQueue`; `spDocument_*` and `MyDocs_*`; `spPowerBi_*`; `spExport*`; `spGetSync*Report` and `spGetMismatchUserPermissionReport`; `spDailySnapshot_*`; `spB2CLoginFlow_*`; and `spAddLogs`.

## 7. Security and configuration

- **Web:** Azure AD B2C + OpenID Connect (policy `-mansfield`), roles claims transformation, cookie policy, CORS, SQL-backed session/cache, and Data Protection keys in the database.
- **Services:** JWT bearer authorization (`FNANAAuthorization`) and CORS policy `MyPolicy`.
- **Configuration sections:** `DLPApiConfig`, `ADWebApiUrl`, `ServiceBus` (topics include `users`, `data-permissions`, `reprocess-autoflow`, and `email-flow`), `EmailConfiguration`, `UrlSetting` (FuelNet/NextGen sign-in/out URLs), `ConnectionStrings:DLPEntities`, and `DefaultAccountManager`.
- **Review items:** committed `appsettings.localhost.json` files contain connection strings and may contain keys; rotate any exposed credentials and move secrets to Key Vault or protected variable groups. The `.vs/` folder is committed. Projects target end-of-life .NET Core 3.1, and some dependencies are legacy (including ADAL, IdentityServer4, and preview Graph packages).

## 8. Gaps and limitations

- No README/documentation, automated tests, or infrastructure-as-code are present in the source repository.
- Service Bus subscription names and downstream DB connections are configured outside the repository, so exact subscription filters and environment topology could not be confirmed.
- Some contract-to-topic routing and deployment details are not fully established by the available source; the diagrams call these out rather than asserting undocumented configuration.
