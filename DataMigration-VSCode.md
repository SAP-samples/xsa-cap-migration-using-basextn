# Data Migration Configuration (VS Code)
Migrating from SAP HANA database to SAP HANA Cloud requires a dedicated user in your SAP HANA source database.
A dedicated user is required for the migration to run for which the user must be created or necessary privileges must be granted to an existing user in your SAP HANA source database. Follow the below steps to assign the privileges:

 **Note:** Ensure that the column order in the source schema for each individual table matches the column order in the corresponding target table
 
1. Login into your source SAP HANA system With Administrator User.

2. Open the SQL Console.

3. (optional) Create a data migration user by executing the following statement:
   
   **Note:** Before executing the statement, replace ```<password>``` with a password that complies with the default SAP HANA password policy. It must have at least 8 characters and comprise of at least one uppercase letter, atleast one lowercase letter and atleast one number.
   
   ```
   CREATE USER <username> PASSWORD <password> NO FORCE_FIRST_PASSWORD_CHANGE;
   ```

4. Grant the necessary privileges to the data migration user. To do that, run the following script in an SQL Console in your source SAP HANA system:

   ```
   GRANT SELECT ON _SYS_REPO.DELIVERY_UNITS TO <username>; -- Only required for migration from XS Classic
   GRANT SELECT ON _SYS_REPO.ACTIVE_OBJECT TO <username>; -- Only required for migration from XS Classic
   GRANT CATALOG READ TO <username>;
   GRANT INIFILE ADMIN TO <username>;
   GRANT TRUST ADMIN TO <username>;
   GRANT CERTIFICATE ADMIN TO <username>;
   GRANT CREATE REMOTE SOURCE TO <username>;
   GRANT EXPORT TO <username>;
   GRANT EXECUTE ON SYS.EXPORT_CATALOG_FOR_MIGRATION_DEV TO <username>;
   DO BEGIN
   	SELECT * FROM PUBLIC.M_SERVICES WHERE SERVICE_NAME = 'diserver';
   	IF ::ROWCOUNT != 0
   	THEN
   		EXEC 'CREATE LOCAL TEMPORARY TABLE #PRIVILEGES LIKE _SYS_DI.TT_API_PRIVILEGES';
   		EXEC 'INSERT INTO #PRIVILEGES (PRINCIPAL_NAME, PRIVILEGE_NAME, OBJECT_NAME) SELECT ''<username>'', PRIVILEGE_NAME, OBJECT_NAME FROM _SYS_DI.T_DEFAULT_DI_ADMIN_PRIVILEGES';
   		EXEC 'CALL _SYS_DI.GRANT_CONTAINER_GROUP_API_PRIVILEGES_WITH_GRANT_OPTION(''_SYS_DI'', #PRIVILEGES, _SYS_DI.T_NO_PARAMETERS, ?, ?, ?)';
   		EXEC 'DROP TABLE #PRIVILEGES';
   		EXEC 'GRANT SELECT ON _SYS_DI.TT_API_PRIVILEGES to <username>';
   		EXEC 'GRANT SELECT ON _SYS_DI.T_DEFAULT_CONTAINER_GROUP_ADMIN_PRIVILEGES to <username>';
   		EXEC 'GRANT SELECT ON _SYS_DI.T_NO_PARAMETERS to <username>';
   	END IF;
   END;
   GRANT SELECT ON SCHEMA _SYS_STATISTICS TO <username>;
   GRANT SELECT ON SCHEMA _SYS_BI TO <username>;
   ```

5. For each schema that you want to migrate, excluding the schemas created by SAP HANA Schemas and HDI Containers service instances, the owner of the schema or any user who has the permissions to grant the required privileges must execute the following statement to grant these permissions to the data migration user:
   
   ```
   CREATE LOCAL TEMPORARY COLUMN TABLE #PRIVILEGES LIKE _SYS_DI.TT_SCHEMA_PRIVILEGES;
   INSERT INTO #PRIVILEGES(PRIVILEGE_NAME, PRINCIPAL_SCHEMA_NAME, PRINCIPAL_NAME) 
   VALUES ('SELECT', '', '<MIGRATION_USER>');
   CALL <SOURCE_SCHEMA>#DI.GRANT_CONTAINER_SCHEMA_PRIVILEGES(#PRIVILEGES, _SYS_DI.T_NO_PARAMETERS, ?, ?, ?);
   DROP TABLE #PRIVILEGES;
   ```
   Replace <MIGRATION_USER> with the appropriate SAP HANA XSA Migration user and <SOURCE_SCHEMA> with the Source schema name.

7. **Note:** If the Source SAP HANA Database is in the Neo environment, then execute the following query:
   
   ```
   GRANT SAP_INTERNAL_HANA_SUPPORT TO <username>; -- Only required when migrating SAP HANA databases in the Neo environment
   ```
   
   
**Note:** 
   
   To grant the necessary privileges for migration using the SAP HANA Cloud self-service migration tool, the target HDI container schema must be accessible by the database user performing the migration. Use the following SQL commands to grant these privileges and run it in the target SAP HANA Cloud database system:
   
   ```
   CREATE LOCAL TEMPORARY COLUMN TABLE #PRIVILEGES LIKE _SYS_DI.TT_SCHEMA_PRIVILEGES;
INSERT INTO #PRIVILEGES(PRIVILEGE_NAME, PRINCIPAL_SCHEMA_NAME, PRINCIPAL_NAME) 
VALUES ('SELECT', '', '<DB_USER>');
CALL <TARGET_SCHEMA>#DI.GRANT_CONTAINER_SCHEMA_PRIVILEGES(#PRIVILEGES, _SYS_DI.T_NO_PARAMETERS, ?, ?, ?);
DROP TABLE #PRIVILEGES;
   ```
   
Replace <DB_USER> with the appropriate SAP HANA Cloud database user and <TARGET_SCHEMA> with the target schema name.

   
Once the necessary privileges are assigned, follow the below steps:

1. Open the Command palette and type, “SAP HANA Application Migration Assistant” and select the command when it appears.

<p align="center">
<img src="images\SAPHanaMigrationAssistant.png" width="700" height="150">
</p>


2. When the migration wizard opens, select the Data Migration Configuration Template as shown below:

<p align="center">
<img src="images\DataMigrationTemplateNew.png" width="600" height="400">
</p>


3. **Enter Source System Details**

   3.1. **Enter Host and Port Details**
   - **Enter SAP HANA Host Name**: SAP HANA host name or IP address
   - **Enter SAP HANA Port Number**: SAP HANA port number (typically 3XX15 for tenant databases)
   
   3.2. **Enter Database Credentials**
   - **Enter the SAP HANA Database Migration User Name**: Migration user username
   - **Enter the SAP HANA Database Migration User Password**: Migration user password

   3.3. **Click Login** to authenticate

   <p align="center">
   <img src="images/loginvsc.png" width="600">
   </p>

   3.4. **Verify Connection**

   - Once authenticated, you'll see a success message. The Next button will be enabled only if all the privileges mentioned in the above step are assigned.

   <p align="center">
   <img src="images/loginEnabled.png" width="600">
   </p>


4. To proceed, click on the **next** button.

5. In the Data Migration Configuration Page of the wizard, select the Data migration configuration sql file from the drop down menu, which would have been created as part of your migrated projects.
   
   **NOTE** During migration, separate data migration configuration files will be created for each schema.

<p align="center">
<img src="images\sqlDM.png" width="750" height="400">
</p>


6. Enter the SAP HANA cloud target schema in the next field.

<p align="center">
<img src="images\schemaDM.png" width="750" height="400">
</p>

7. Click on the finish button.

8. Once the finish button is clicked, the content of the DataMigration.sql file in your project is executed and the pop-up message, "Data migration Configuration completed successfully" appears if there are no errors.

<p align="center">
<img src="images\schemaDM2.png" width="450" height="150">
</p>


After completing the above steps, proceed with the Self Service Migration tool to migrate your data from SAP HANA database to SAP HANA Cloud. Use the Data Migration User created in Step 3 to start the migration process.

## Post-Migration Cleanup

> [!WARNING]
> The migration user holds broad system privileges including `INIFILE ADMIN`, `TRUST ADMIN`, `CERTIFICATE ADMIN`, `CREATE REMOTE SOURCE`, `EXPORT`, and HDI container-group admin privileges with grant option. These must be revoked or the user must be dropped immediately after migration is complete to avoid leaving a standing over-privileged account.

Once data migration is complete, execute the following in an SQL Console on your **source SAP HANA system** as an Administrator:

```sql
-- Revoke system privileges
REVOKE SELECT ON _SYS_REPO.DELIVERY_UNITS FROM <username>;
REVOKE SELECT ON _SYS_REPO.ACTIVE_OBJECT FROM <username>;
REVOKE CATALOG READ FROM <username>;
REVOKE INIFILE ADMIN FROM <username>;
REVOKE TRUST ADMIN FROM <username>;
REVOKE CERTIFICATE ADMIN FROM <username>;
REVOKE CREATE REMOTE SOURCE FROM <username>;
REVOKE EXPORT FROM <username>;
REVOKE EXECUTE ON SYS.EXPORT_CATALOG_FOR_MIGRATION_DEV FROM <username>;
REVOKE SELECT ON SCHEMA _SYS_STATISTICS FROM <username>;
REVOKE SELECT ON SCHEMA _SYS_BI FROM <username>;

-- Revoke HDI container-group API privileges (if diserver is present)
DO BEGIN
  SELECT * FROM PUBLIC.M_SERVICES WHERE SERVICE_NAME = 'diserver';
  IF ::ROWCOUNT != 0
  THEN
    EXEC 'CREATE LOCAL TEMPORARY TABLE #PRIVILEGES LIKE _SYS_DI.TT_API_PRIVILEGES';
    EXEC 'INSERT INTO #PRIVILEGES (PRINCIPAL_NAME, PRIVILEGE_NAME, OBJECT_NAME) SELECT ''<username>'', PRIVILEGE_NAME, OBJECT_NAME FROM _SYS_DI.T_DEFAULT_DI_ADMIN_PRIVILEGES';
    EXEC 'CALL _SYS_DI.REVOKE_CONTAINER_GROUP_API_PRIVILEGES(''_SYS_DI'', #PRIVILEGES, _SYS_DI.T_NO_PARAMETERS, ?, ?, ?)';
    EXEC 'DROP TABLE #PRIVILEGES';
    EXEC 'REVOKE SELECT ON _SYS_DI.TT_API_PRIVILEGES FROM <username>';
    EXEC 'REVOKE SELECT ON _SYS_DI.T_DEFAULT_CONTAINER_GROUP_ADMIN_PRIVILEGES FROM <username>';
    EXEC 'REVOKE SELECT ON _SYS_DI.T_NO_PARAMETERS FROM <username>';
  END IF;
END;

-- Revoke schema-level SELECT grants for each migrated schema
REVOKE SELECT ON SCHEMA "<SCHEMA_NAME>" FROM <username>;

-- Revoke Neo-only privilege if applicable
-- REVOKE SAP_INTERNAL_HANA_SUPPORT FROM <username>;

-- Drop the migration user if it was created solely for this migration
DROP USER <username>;
```

If the user must be retained (e.g. it pre-existed), drop only the migration-specific privileges above and rotate the password.

## For more details, refer to the official documentation:
  
https://help.sap.com/docs/hana-cloud/sap-hana-cloud-migration-guide/database-migration-using-self-service-migration-tool
