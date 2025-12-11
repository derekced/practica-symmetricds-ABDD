FROM mysql:8.0

# Copy persistent config to enable creating functions without SUPER when binlog is on
COPY my.cnf /etc/mysql/conf.d/my.cnf

# Ensure config isn't world-writable so MySQL will read it
RUN chmod 0444 /etc/mysql/conf.d/my.cnf
