FROM mysql:8.0

# copy the initialization script to diectirory where: mysql automatically executes .sql/.sh files here on first startup
COPY init.sql /docker-entrypoint-initdb.d/ 

CMD ["mysqld", "--default-authentication-plugin=mysql_native_password"]

# References
# - https://dev.mysql.com/doc/refman/8.0/en/docker-mysql-more-topics.html

