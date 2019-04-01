LibreTime uses PostgreSQL as the Database engine. In order to track changes to the schema, there are directories under [/airtime_mvc/application/controllers](https://github.com/LibreTime/libretime/tree/master/airtime_mvc/application/controllers) that dictate how to upgrade and downgrade the database schema.

Since LibreTime currently uses the PropelORM v1 there are a number of additional steps that you need to perform every time you want to change the schema. This is located at https://github.com/LibreTime/libretime/blob/master/airtime_mvc/build/schema.xml or in the (airtime_mvc/build/schema.xml)[https://github.com/LibreTime/libretime/tree/master/airtime_mvc/build/schema.xml] file. 

Once you have made a change to this file you need to run propel-gen from inside of the `airtime_mvc/build` directory  running `../../vendor/bin/propel-gen` should recreate the propel classes to contain your schema change.

You will also need to tell the application itself how to upgrade users by adding a new model to [airtime-mvc/application/upgrade/Upgrades.php](https://github.com/LibreTime/libretime/blob/master/airtime_mvc/application/upgrade/Upgrades.php) and translating the schema change directly into postgresql code in a new directory under `airtime_mvc/application/controllers/upgrade_sql/airtime_3.0.0-alpha.VERSIONNUMBER/upgrade.sql` and how to undo the change under `airtime_mvc/application/controllers/downgrade_sql/airtime_3.0.0-alpha.VERSIONNUMBER/downgrade.sql` 

See these lines of code 
```php
class AirtimeUpgrader300alpha7 extends AirtimeUpgrader
{
    protected function getSupportedSchemaVersions() {
        return array(
            '3.0.0-alpha.6'
        );
    }

    public function getNewVersion() {
        return '3.0.0-alpha.7';
    }
}
```
 for an example of the Upgrades.php function that is needed for each database change. You will need to build off of a previous schema version so you might need to refactor a PR a couple of times if other database schemas are merged after you wrote your PR. See below for a link to an ongoing discussion on the best practices for versioning. The paragraph below will be changed once a consensus is made with an example for the new versioning schema and this sentence will be removed.

Historically, the project has used the same versioning for the database schema as the LibreTime releases. This made it difficult to keep the database up to date if users were running LibreTime from the tip of git. Thus it was [decided](https://github.com/LibreTime/libretime/pull/776#issuecomment-477288620) to decouple the schema version from the LibreTime release version. Any change that requires modifying the database should include directories under `/airtime_mvc/application/controllers/upgrade_sql/` and `/airtime_mvc/application/controllers/downgrade_sql/` with a version number one greater that the highest existing number. Numbering starts at 10 and increments on each modification.