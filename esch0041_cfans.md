These are the changes in my sandbox, relative to commit 7ca0e59e37494aa2924f83d7618bae8025f9f271 on 22 September 2016
```
root@esch0041:/home/galaxy/galaxy-ethercalc# git fetch
root@esch0041:/home/galaxy/galaxy-ethercalc# git diff origin
diff --git a/etc-init.d-galaxy_docker b/etc-init.d-galaxy_docker
index a4351f1..435fdd2 100644
--- a/etc-init.d-galaxy_docker
+++ b/etc-init.d-galaxy_docker
@@ -16,7 +16,7 @@ set -e
 export PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
 
 BASE=galaxy_stable
-SCRIPT_HOME=/home/ucosm/reticulum
+SCRIPT_HOME=/home/galaxy/galaxy-ethercalc
 
 # modify enviroment variables below (if any) in /etc/default/$BASE (/etc/default/galaxy_stable)
 GALAXY_COMPOSE=${SCRIPT_HOME}/galaxy-compose.yml
diff --git a/galaxy-compose.yml b/galaxy-compose.yml
index 6f2c2c7..7f727e3 100644
--- a/galaxy-compose.yml
+++ b/galaxy-compose.yml
@@ -30,9 +30,9 @@ galaxy:
     #     https://quay.io/repository/bgruening/galaxy/image/17ee75162915f5fcc8a61ca4ca538a492e9648dbbc479cf166458c4ab34c4ae1?tab=vulnerabilities
     - NONUSE=condor
     # TODO update admin user identifier(s); this is a comma-separated list
-    - GALAXY_CONFIG_ADMIN_USERS=you@somedomain
+    - GALAXY_CONFIG_ADMIN_USERS=eschen@alumni.princeton.edu
     # TODO update brand
-    - GALAXY_CONFIG_BRAND='unbranded W4M'
+    - GALAXY_CONFIG_BRAND='Pictoris W4M'
     # - GALAXY_CONFIG_MASTER_API_KEY=32-hexadecimal-lowercase-characters-used-for-bootstrapping-galaxy
   links:
     - redis
```