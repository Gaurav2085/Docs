FNANA (FuelNet Access & Administration) – Architecture & Workflow
Source: Mansfield-Oil/FNANA-FuelNet. The repo has no README, so everything below is derived from the code, csproj/appsettings, SQL project and CI/CD YAML. Items marked (inferred) are deductions, not explicit in code.

1. Purpose
Central admin portal ("AnA" = Access & Administration) for Mansfield's FuelNet ecosystem. It manages:

Customer organizations, users, invitations (incl. MOC/internal and legacy-migration invites)
Permissions: data objects/groups, navigation items (menus), profiles, business areas
Provisioning of the same user/permissions into downstream systems: Entinuum, TankData, eFuel, CardData, OLAP Common DB, FuelNet AnA DB
Identity in Azure AD B2C (via Microsoft Graph), email notifications, SharePoint "My Docs" groups, Power BI reports, audit/sync reports.
2. Solution layout (FNANA/)
Project	Type (netcoreapp3.1)	Role
Mansfield.FN.AnA.WebApp (.Web.csproj)	ASP.NET Core MVC	Admin UI; B2C/OpenID login, cookie+SQL session, Data Protection keys in DB; Controllers → Helpers → REST calls to DLP API, AzureGraph API, Producer API
Service.DLP	ASP.NET Core Web API (~208 endpoints)	Core business API; Controller → DAL → SQL (DLPEntities, EF/ADO + stored procs). Controllers: User, Organization, Invite, ApplicationDataObject, DataPermission, NavigationItem(+Profile), Setup, MasterData, ExternalMasterData, Notification, Communication, Efuel, Entinuum, TankData, OLAPCommon, FuelNetAnA
Service.Manager	Class library	Service-layer clients (IxxxManager/xxxService) used by Web & Consumers to call DLP, FuelNet WCF service (Connected Service), Email (SMTP), ServiceBus API
Service.AzureGraph	ASP.NET Core Web API (JWT bearer, API-versioned api/v{v}/User)	Wraps MS Graph: create/update/enable/disable/reset-password B2C users, custom attributes, multi-tenant (Tenant(s))
ServiceBus.Producer	ASP.NET Core Web API (Swagger)	Publishes JSON messages to Azure Service Bus topics (MessagingController, MessagePublisher)
ServiceBus.Contracts	Library	Message DTOs (UserCreated/Updated/Deleted/Migrated/StatusChanged/MasterAccountStatusChanged/Cloned, UserPermissionUpdated, GroupPermissionUpdated, OrganizationPermissionUpdated, OrganizationAutoFlow, OrganizationDataEmailFlow, OLAPCommonNewUser/MigratedUser, SharePointAccess, …)
ServiceBus.Consumers	Windows Service (Generic Host, UseWindowsService)	~40 BackgroundService workers, one per (target system × message type)
Database.DLP	SQL Server database project (.sqlproj)	~72 tables, ~220 stored procs, UDTs (UDT_IntList, UDT_StringList, …), functions, post-deploy seed scripts, permissions
FNANA_CICD, MFA, PowerShell Scripts - SharePoint	Infra	Azure DevOps YAML, MFA email/legacy assets (ocean_blue), SharePoint export script
Solutions: AnA.sln (all), AnA.AzureGraph.sln, AnA.ServiceBus.sln, AnA.DataBase.sln. Key packages: Azure.Messaging.ServiceBus 7.18, Microsoft.Graph 3.19, AzureADB2C.UI / OpenIdConnect / JwtBearer, IdentityServer4 4.1, EF Core 3.1/5.0 SqlServer, EF6, DistributedSqlServerCache, DataProtection.EFCore, System.ServiceModel (WCF), CsvHelper, Swashbuckle, Newtonsoft.Json.

3. Architecture diagram

4. Workflow diagrams
4.1 User creation / invitation → provisioning
Unable to render rich display

Parse error on line 22:
...sage returned true; else retry)
-----------------------^
Expecting 'SPACE', 'NEWLINE', 'INVALID', 'create', 'box', 'autonumber', 'activate', 'deactivate', 'title', 'legacy_title', 'acc_title', 'acc_descr', 'acc_descr_multiline_value', 'loop', 'rect', 'opt', 'alt', 'par', 'par_over', 'critical', 'break', 'participant', 'participant_actor', 'destroy', 'note', 'links', 'link', 'properties', 'details', 'ACTOR', got 'else'

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

sequenceDiagram
  autonumber
  actor A as Admin
  participant W as WebApp
  participant D as DLP API
  participant G as AzureGraph API
  participant P as Producer API
  participant S as Service Bus (users topic)
  participant C as Consumers
  participant X as Entinuum/TankData/eFuel/OLAP/FuelNetAnA
  A->>W: Invite user (org, permissions)
  W->>D: Create Invitation (spCreateInvitation, access+data perms)
  D-->>W: Invitation + email (SMTP)
  Note over A,W: Invitee verifies account, accepts terms
  W->>G: Create B2C user (Graph)
  W->>D: Save user + permissions (spCreate*User, spSaveUserDataPermissions)
  W->>P: POST api/Messaging/user
  P->>S: UserCreated {messageType=UserCreated}
  S->>C: per-system subscription
  C->>D: Create user in target system (spCreateEntinuumUser, spCreateTankDataUser, spCreateEfuelUser, spCreateOLAPCommonDbUser…)
  D->>X: Provisioned
  C-->>S: CompleteMessage (only if ProcessMessage returned true; else retry)
4.2 Permission change (user / group / organization)

4.3 Lifecycle & other flows

Note: PublishOrganizationDataNotificationUpdate uses the reprocess-autoflow topic; delayed delivery is supported via ScheduledEnqueueTime.

4.4 CI/CD (Azure DevOps, pool Aurora)

Guard: non-main branches fail validation if resolved server is a *_prod_server. Apps: azuregraph, consumer, database, dlp, producer, web.

5. Consumers – worker matrix
Base WorkerService<T> creates a ServiceBusProcessor(topic, subscription) (MaxConcurrentCalls=5, manual complete). Config per worker under ServiceBusConfig:*Config.

Target	Messages handled
Entinuum	UserCreated, UserUpdated, UserStatusChanged, UserDeleted (Migrated commented out)
TankData	Created, Updated, StatusChanged, Deleted, UserMasterAccountStatusChanged, User/Group/Organization PermissionUpdated
EFuel	Created, Updated, StatusChanged, Deleted, User/Group/Org PermissionUpdated
CardData	User/Group/Org PermissionUpdated
OLAPCommon	OLAPCommonNewUser, User/Group/Org PermissionUpdated
FuelNetAnA	OrganizationAutoFlow (org permission), OrganizationDataNotificationUpdate, EMailFlow
6. Database (FuelNetAnA, SQL Server)
Domain groups of tables:

Org: Organization, OrganizationDomains, OrganizationContact, OrganizationAccountManager, OrganizationBrandCompanies, OrganizationBusinessArea, OrganizationAutoFlow
Users/Identity: User, UserType, UserProfiles, UserPreference, ThemePreference, LanguagePreference, ContactPreference, UserTermsAndPolicies, UserSignInAudit, B2CRefreshData, ImpersonationAudit
Invitations: Invitation, InvitationUsers, InvitationUserCompany, InvitationAccessPermissions, InvitationDataPermissions, MOCUserInvitation, MigrationInvitation(+Users), Legacy_to_OrgName
Data permissions: BusinessArea, DataSource, DataGroups, DataGroupDataObjects, DataGroupAutoFlow, UserDataGroups, OrganizationDataObjects, UserDataObjects, DataObjectSyncQueue, Added/DeletedPermissionAudit, CloneUserPermissions, *_SnapShot (daily snapshots)
Navigation/menus: NavigationItem(+Type/Tags/PropertyKeys), Profiles, ProfileNavigationItems, OrganizationNavigationItems, UserNavigationItems, MenuGroups, Dashboard*/UserDashboardSections, UserPageGridPreferences
Docs/Reports: MyDocsFolders/Groups/FolderGroups/UserGroups, SharePointGroups, SharePointSecurityGroups, PowerBiReports, ReportConfiguration, ReportServerConfiguration
Platform: DataProtectionKeys, SQLSessions, Logs, StepResult, FuelNetNextGenFeedback
Stored-proc families: spCreate*User/spMigrate*User/spDelete*User/sp*ChangeUserStatus per system; spProcessPermissionsFor* & spSync*Permissions; spProcess*AutoFlowQueue; spDocument_*/MyDocs_*; spPowerBi_*; spExport*; spGetSync*Report/spGetMismatchUserPermissionReport; spDailySnapshot_*; spB2CLoginFlow_*; spAddLogs.

7. Security & config
Web: Azure AD B2C + OpenIdConnect (policy "-mansfield"), roles claims transformation, cookie policy, CORS, SQL-backed session/cache, DataProtection keys in DB.
Services: JWT bearer (FNANAAuthorization), CORS "MyPolicy".
Config sections: DLPApiConfig, ADWebApiUrl, ServiceBus (topics: users, data-permissions, reprocess-autoflow, email-flow), EmailConfiguration, UrlSetting (FuelNet/NextGen sign-in/out URLs), ConnectionStrings:DLPEntities, DefaultAccountManager.
⚠ Review: appsettings.localhost.json files are committed and contain connection strings (and likely keys) – should be rotated/moved to Key Vault/variable groups; .vs/ folder is committed; targets EOL .NET Core 3.1; legacy packages (ADAL, IdentityServer4, Graph preview).
8. Gaps
No README/docs, no automated tests, and no IaC in the repo; Service Bus subscription names and downstream DB connections are configured outside the repo (variable groups/appsettings), so exact subscription filters and environment topology couldn't be confirmed.

