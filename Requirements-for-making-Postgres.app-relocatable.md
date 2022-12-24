1. Postgres.app should be able to start from other locations or with other names (eg. /Applications/Postgres-Beta.app or ~/Applications/Postgres.app) **[required]**

2. Postgres.app should be able to launch from the disk image **[nice to have]**

3. Postgres.app should continue working if user moves or renames the app **[required]** (ideally without any intervention from the user)

4. Postgres.app should not register a login item when launched from disk image **[required]**

5. Postgres.app should not register multiple login items **[nice to have]**

6. Postgres.app should not launch more than one menu helpers **[required]**

7. User should be able to run servers from two different versions of Postgres.app **[nice to have]**

8. User should have an easy way to check the exact path of binaries that are running for a server **[required]**

9. If the user has multiple versions of Postgres.app on their system, they share user defaults and data directories **[required]**

10. Allow to compile client applications (e.g. drivers like `psycopg2`) against Postgres.app **[required]**

11. Allow to compile extensions against Postgres.app **[nice to have]**