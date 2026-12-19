EpicBook Production Deployment Troubleshooting
Assignment: DMI Cohort 3 --- Assignment 07: The EpicBook Capstone
Task: Task 7 --- Deploy and Verify the Stack on an AWS EC2 VM
Deployment environment: Ubuntu 24.04 on AWS EC2, Docker Engine and
Docker Compose

Public application URL at the time of troubleshooting:
http://3.234.140.184
This document records the production-deployment issues encountered,
how they were diagnosed, why the selected fixes were appropriate, and
the lessons learned. Keep secrets such as .env passwords, private
keys, and database credentials out of screenshots and version control.

1. Deployment architecture
The EpicBook deployment uses four Compose services:
- reverse-proxy: Nginx, the public entry point. It publishes host
  port 80.
- frontend: Serves the application frontend.
- backend: Node.js/Express application, listening internally on
  port 8080.
- database: MySQL 8.0, storing application data.
The intended request path is:
Browser
   |
   | HTTP :80
   v
Nginx reverse proxy
   |                 \
   | /                \ /assets/
   v                   v
Backend             Frontend
   |
   | MySQL connection over the internal back-tier network
   v
Database
Only the reverse proxy should publish a public application port. The
frontend, backend, and database communicate over Docker networks and
should not expose their application/database ports directly to the
internet.

The MySQL data directory is persisted using the named Compose volume:
volumes:
  - db_data:/var/lib/mysql
This volume is important: database files survive ordinary container
stops and recreation.
2. Issue one --- Books were missing from the website
Symptoms
The website loaded, but no books were displayed.

The backend and database containers appeared to be running, and the
health endpoint responded successfully. However, a successful health
check only showed that the backend could authenticate to its configured
database. It did not prove that the expected book records existed.
Diagnosis: database-name mismatch
The Compose environment initially specified:
MYSQL_DATABASE=epicbook_db
However, the supplied SQL schema and seed files selected a database
named:
USE bookstore;
The database initialization setting and SQL files therefore expected
different database names.

The MySQL Docker image uses initialization environment variables and
scripts when it initializes an empty data directory. The existing
database data directory was already persisted in db_data. Changing
.env after initialization does not rename an existing database,
migrate its contents, or automatically rerun initialization scripts.
Why we did not delete the volume
Deleting the database volume (for example, with
docker compose down -v) would have destroyed the persistent MySQL
data. That would have been an unnecessarily destructive first response.

Instead, we chose a non-destructive recovery: create the database
expected by the supplied SQL files, grant the application account
access, and populate it.
Resolution
The .env setting was changed to:
MYSQL_DATABASE=bookstore
The bookstore database was then created manually inside MySQL:
CREATE DATABASE IF NOT EXISTS bookstore;
The application account was granted access:
GRANT ALL PRIVILEGES ON bookstore.* TO 'epicbook_app'@'%';
The grant was checked with:
SHOW GRANTS FOR 'epicbook_app'@'%';
The schema and seed files were then applied in dependency order.

Important observation: When we later inspected bookstore, it
already contained the five tables Author, Book, Cart, Cartbook,
and Checkout. The schema import was not rerun during this resumed
troubleshooting session. The backend's Sequelize synchronization can
create application tables. We therefore checked the existing tables and
row counts before importing seed data.
Check the existing data before importing
sudo docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot bookstore -e "
  SELECT COUNT(*) AS total_authors FROM Author;
  SELECT COUNT(*) AS total_books FROM Book;
  "'
At the time of diagnosis, both counts were zero.
Import authors first
sudo docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot' \
  < db/author_seed.sql
Verification returned 53 authors.
Import books second
sudo docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot' \
  < db/books_seed.sql
Verification returned 54 books:
sudo docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot bookstore -e "
  SELECT COUNT(*) AS total_books FROM Book;
  SELECT id, title, AuthorId FROM Book ORDER BY id LIMIT 10;
  "'
Authors were imported first because each book references an author
through AuthorId. With foreign-key checks in place, the referenced
author records need to exist when the book rows are inserted.
Verify the backend uses the same database
The running backend's environment was checked:
sudo docker compose exec backend printenv DB_NAME
It returned:
bookstore
This confirmed that the backend was configured to query the database we
had populated. The backend did not need to be recreated because its
running environment already contained the correct DB_NAME.
Result
- bookstore contained 53 authors.
- bookstore contained 54 books.
- The backend was configured to use bookstore.
- The books appeared on the public EpicBook website.
3. Issue two --- Reverse proxy could not bind to port 80
Symptom
The reverse-proxy container exited. Its inspection output reported:
failed to set up container networking:
failed to bind host port 0.0.0.0:80/tcp:
address already in use
Diagnosis
The Ubuntu host had a system-level Nginx service running in addition to
the Nginx reverse proxy defined in Docker Compose.

Both attempted to listen on host port 80. Only one process can own the
same host IP/port binding at a time.

We identified the process with:
sudo ss -tulpn | grep ':80 '
We checked the host service with:
sudo systemctl status nginx --no-pager
The host-level Nginx service was active and enabled, meaning it could
start automatically during boot.
Resolution
The host-level Nginx service was stopped and disabled:
sudo systemctl disable --now nginx
This stopped the host service and prevented it from automatically
starting on subsequent boots. It did not uninstall Nginx or delete the
old website files.

After confirming that host port 80 was free, the Docker reverse proxy
could use it:
sudo docker compose up -d reverse-proxy
The Compose status and public application were then checked.
Lesson
Before publishing a container port, inspect the host to ensure another
service is not already listening on that port. A container can have a
valid image and configuration yet fail to start because the host port is
occupied.
4. Issue three --- Low available memory on the EC2 instance
Symptoms and measurements
The EC2 instance had approximately 909 MiB of RAM and no swap
configured. At one point, the system reported:
Mem: 909Mi total
     877Mi used
      47Mi free
      31Mi available
Swap: 0B
Container statistics showed MySQL was the largest memory consumer among
the running application containers at that time:

  Container     Approximate memory usage
  Backend                      31.75 MiB
Database                     352.2 MiB
Frontend                     3.387 MiB

These are point-in-time measurements, not fixed resource requirements.

Low available memory can cause slower startup and builds, memory reclaim
activity, poor responsiveness, or processes being terminated by the
Linux OOM killer. Swap is slower than physical RAM and is a safety
buffer, not a substitute for sufficient memory.
Check disk space
Before creating swap, available disk space was checked:
df -h /
The root filesystem had approximately 4.0 GB available, so a 1 GB swap
file was considered reasonable for this lab instance.
Create and enable 1 GB swap
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
The file permissions were restricted so only root could access it.

Swap was verified with:
free -h
swapon --show
The system then showed a 1 GB swap area. Swap usage increased as Linux
moved some memory pages out of RAM.
Make swap persistent
An entry was added to /etc/fstab:
/swapfile none swap sw 0 0
This instructs Ubuntu to enable the swap file at boot. The entry should
be present only once.
Lesson
Monitor both RAM and disk space when running a multi-container
application on a small VM. Swap can reduce the risk of memory
exhaustion, but it is much slower than RAM. If the workload consistently
depends heavily on swap, consider a VM with more physical memory and
review application/database resource usage.
5. Verification commands
Use these checks after deployment or recovery.
Check Compose service status
sudo docker compose ps
Confirm that all four services are running and healthy. If a service is
unhealthy or exited, inspect its logs rather than repeatedly restarting
it.
Inspect service logs
sudo docker compose logs --tail=50 backend
sudo docker compose logs --tail=50 database
sudo docker compose logs --tail=50 reverse-proxy
Check the backend's configured database
sudo docker compose exec backend printenv DB_NAME
Expected value:
bookstore
Check database record counts
sudo docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot bookstore -e "
  SELECT COUNT(*) AS total_authors FROM Author;
  SELECT COUNT(*) AS total_books FROM Book;
  "'
Expected counts at the time of this deployment recovery:
- Authors: 53
- Books: 54
Test the reverse-proxy health endpoint locally
curl -i http://localhost/health
The application health endpoint should return a successful response when
the backend and database connection are healthy.
Test the public application
Open:
http://3.234.140.184
Confirm that the EpicBook page loads and displays the seeded books. If
the EC2 public IP changes, use the current public IP shown in the AWS
console.
Check host port listeners
sudo ss -tulpn
For this deployment, the public application entry point should be the
Docker reverse proxy on port 80. Confirm the EC2 security group also
restricts SSH to the user's IP and exposes HTTP port 80 as required by
the assignment. Do not expose MySQL, frontend, or backend ports
publicly.
6. Operational cautions
- Do not use docker compose down -v unless intentionally deleting
  the persistent database volume.
- A normal docker compose down does not remove named volumes, but it
  does stop and remove the Compose containers and networks.
- Changing .env does not automatically change the environment of an
  already-running container. Recreate the affected service when a
  changed environment variable needs to take effect.
- MySQL initialization scripts are not automatically replayed against
  an already-initialized data directory.
- Check table row counts before importing seed files again.
  Re-importing seed data may cause duplicate-key errors or duplicate
  records, depending on the SQL statements.
- Never print or commit the production .env file. Keep it excluded
  from Git and restrict its permissions.
- Do not assume a healthy HTTP endpoint proves that the expected
  records exist. Check the database contents and test the actual
  application behaviour.
- Keep an eye on EC2 costs. Stop or terminate cloud resources when the
  assignment no longer requires them, while understanding the effect
  on availability and persistent storage.
7. Key DevOps lessons
1. Configuration consistency: Compose environment variables,
   backend configuration, and SQL scripts must agree on database names
   and connection details.
2. Persistent data lifecycle: Containers are replaceable;
   persistent volumes hold database state. Configuration changes do not
   automatically migrate volume contents.
3. Database dependencies: Import referenced parent records before
   child records when foreign keys require that order.
4. Least exposure: Publish only the reverse proxy and keep
   application and database services on internal Docker networks.
5. Port ownership: Diagnose host port conflicts with socket/process
   inspection and service status commands.
6. Resource monitoring: Check RAM, swap, disk, and container usage
   when builds or services are slow or unstable.
7. Evidence-based troubleshooting: Use logs, docker inspect,
   healthchecks, SQL queries, and curl to find the cause before
   changing the system.
8. Safe recovery: Preserve data first; avoid destructive cleanup
   commands unless their consequences are understood and explicitly
   intended.
8. Deployment recovery outcome
The troubleshooting session resolved the database-name mismatch,
populated the database with the supplied author and book records,
resolved the host Nginx port-80 conflict, and configured 1 GB of
persistent swap on the EC2 instance.

The live EpicBook website subsequently displayed its books.

Next verification task: Confirm all four Compose services are
healthy and verify the EC2 security group exposes only the required
public ports (SSH restricted to the user's IP and HTTP port 80 to the
internet), with no public database, frontend, or backend ports.