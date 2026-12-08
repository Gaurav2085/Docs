
FNANA (FuelNet Access & Administration) – Architecture & Workflow
Source: Mansfield-Oil/FNANA-FuelNet. The repo has no README, so everything below is derived from the code, csproj/appsettings, SQL project and CI/CD YAML.

1. Purpose
Central admin portal ("AnA" = Access & Administration) for Mansfield's FuelNet ecosystem. It manages:

Customer organizations, users, invitations (incl. MOC/internal and legacy-migration invites)
Permissions: data objects/groups, navigation items (menus), profiles, business areas
Provisioning of users and permissions into downstream systems: Entinuum, TankData, eFuel, CardData, OLAP Common DB, FuelNet AnA DB
Identity in Azure AD B2C (via Microsoft Graph), email notifications, SharePoint "My Docs" groups, Power BI reports, audit/sync reports.
2. Solution layout (FNANA/)
Project	Type (netcoreapp3.1)	Role
Mansfield.FN.AnA.WebApp	ASP.NET Core MVC	Admin UI; B2C/OpenID login, cookie + SQL session, Data Protection keys in DB; Controllers → Helpers → REST calls to DLP API, AzureGraph API, Producer API
Service.DLP	ASP.NET Core Web API (~208 endpoints)	Core business API; Controller → DAL → SQL (DLPEntities, stored procs). Controllers: User, Organization, Invite, ApplicationDataObject, DataPermission, NavigationItem(+Profile), Setup, MasterData, ExternalMasterData, Notification, Communication, Efuel, Entinuum, TankData, OLAPCommon, FuelNetAnA
Service.Manager	Class library	Service-layer clients used by Web and Consumers to call DLP, the FuelNet WCF service, email (SMTP) and the ServiceBus API
Service.AzureGraph	ASP.NET Core Web API (JWT bearer, api/v{v}/User)	Wraps MS Graph: create/update/enable/disable/reset-password B2C users, custom attributes, multi-tenant
ServiceBus.Producer	ASP.NET Core Web API (Swagger)	Publishes JSON messages to Azure Service Bus topics
ServiceBus.Contracts	Library	Message DTOs (UserCreated/Updated/Deleted/Migrated/StatusChanged/MasterAccountStatusChanged/Cloned, UserPermissionUpdated, GroupPermissionUpdated, OrganizationPermissionUpdated, OrganizationAutoFlow, OrganizationDataEmailFlow, OLAPCommonNewUser/MigratedUser, SharePointAccess)
ServiceBus.Consumers	Windows Service (Generic Host)	~40 BackgroundService workers, one per target system and message type
Database.DLP	SQL Server database project	~72 tables, ~220 stored procs, UDTs, functions, post-deploy seed scripts
FNANA_CICD, MFA, PowerShell Scripts - SharePoint	Infra	Azure DevOps YAML, MFA email/legacy assets, SharePoint export script
Solutions: AnA.sln (all), AnA.AzureGraph.sln, AnA.ServiceBus.sln, AnA.DataBase.sln. Key packages: Azure.Messaging.ServiceBus 7.18, Microsoft.Graph 3.19, AzureADB2C.UI / OpenIdConnect / JwtBearer, IdentityServer4 4.1, EF Core 3.1/5.0, EF6, DistributedSqlServerCache, DataProtection.EFCore, System.ServiceModel (WCF), CsvHelper, Swashbuckle, Newtonsoft.Json.

3. Architecture diagram

4. Workflow diagrams
4.1 User creation / invitation to provisioning

4.2 Permission change (user / group / organization)

4.3 Producer endpoints and topics

Note: PublishOrganizationDataNotificationUpdate uses the reprocess-autoflow topic; delayed delivery is supported via ScheduledEnqueueTime.

4.4 CI/CD (Azure DevOps, pool Aurora)

Guard: non-main branches fail validation if the resolved server is a *_prod_server. Apps: azuregraph, consumer, database, dlp, producer, web.

5. Consumers – worker matrix
Base WorkerService<T> creates a ServiceBusProcessor(topic, subscription) (MaxConcurrentCalls=5, manual complete). Config per worker is under ServiceBusConfig:*Config.

Target	Messages handled
Entinuum	UserCreated, UserUpdated, UserStatusChanged, UserDeleted (Migrated is commented out)
TankData	Created, Updated, StatusChanged, Deleted, UserMasterAccountStatusChanged, User/Group/Organization PermissionUpdated
EFuel	Created, Updated, StatusChanged, Deleted, User/Group/Organization PermissionUpdated
CardData	User/Group/Organization PermissionUpdated
OLAPCommon	OLAPCommonNewUser, User/Group/Organization PermissionUpdated
FuelNetAnA	OrganizationAutoFlow, OrganizationDataNotificationUpdate, EMailFlow
6. Database (FuelNetAnA, SQL Server)
Org: Organization, OrganizationDomains, OrganizationContact, OrganizationAccountManager, OrganizationBrandCompanies, OrganizationBusinessArea, OrganizationAutoFlow
Users/Identity: User, UserType, UserProfiles, UserPreference, ThemePreference, LanguagePreference, ContactPreference, UserTermsAndPolicies, UserSignInAudit, B2CRefreshData, ImpersonationAudit
Invitations: Invitation, InvitationUsers, InvitationUserCompany, InvitationAccessPermissions, InvitationDataPermissions, MOCUserInvitation, MigrationInvitation(+Users), Legacy_to_OrgName
Data permissions: BusinessArea, DataSource, DataGroups, DataGroupDataObjects, DataGroupAutoFlow, UserDataGroups, OrganizationDataObjects, UserDataObjects, DataObjectSyncQueue, Added/DeletedPermissionAudit, CloneUserPermissions, *_SnapShot (daily snapshots)
Navigation/menus: NavigationItem(+Type/Tags/PropertyKeys), Profiles, ProfileNavigationItems, OrganizationNavigationItems, UserNavigationItems, MenuGroups, Dashboard sections, UserPageGridPreferences
Docs/Reports: MyDocsFolders/Groups/FolderGroups/UserGroups, SharePointGroups, SharePointSecurityGroups, PowerBiReports, ReportConfiguration, ReportServerConfiguration
Platform: DataProtectionKeys, SQLSessions, Logs, StepResult, FuelNetNextGenFeedback
Stored-proc families: per-system create/migrate/delete user and change-status procs; spProcessPermissionsFor* and spSync*Permissions; spProcess*AutoFlowQueue; spDocument_* and MyDocs_*; spPowerBi_*; spExport*; spGetSync*Report and spGetMismatchUserPermissionReport; spDailySnapshot_*; spB2CLoginFlow_*; spAddLogs.

7. Security & config
Web: Azure AD B2C + OpenIdConnect (policy "-mansfield"), roles claims transformation, cookie policy, CORS, SQL-backed session/cache, Data Protection keys in DB.
Services: JWT bearer (FNANAAuthorization), CORS policy "MyPolicy".
Config sections: DLPApiConfig, ADWebApiUrl, ServiceBus (topics: users, data-permissions, reprocess-autoflow, email-flow), EmailConfiguration, UrlSetting (FuelNet/NextGen sign-in/out URLs), ConnectionStrings:DLPEntities, DefaultAccountManager.
Review items: appsettings.localhost.json files are committed and contain connection strings (and likely keys), so they should be rotated and moved to Key Vault or variable groups. The .vs/ folder is committed. Projects target end-of-life .NET Core 3.1. Some packages are legacy (ADAL, IdentityServer4, preview Graph).
8. Gaps
No README/docs, no automated tests, and no IaC in the repo. Service Bus subscription names and downstream DB connections are configured outside the repo, so exact subscription filters and the environment topology couldn't be confirmed.
