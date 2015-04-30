##Overview

[Redis](http://redis.io/) is an open source, key-value cache, and store system.  Often classified as [NoSQL](http://en.wikipedia.org/wiki/NoSQL), it is more accurately referred to as, a data structure server. Though, redis is similar to [Memcached](http://memcached.org/) (some argue faster), in general, it has more features, and greater flexibility.

###Installation on Ubuntu

[Redis](http://redis.io/) can be installed on an Ubuntu Machine as follows:

```
# Redis Client
sudo apt-get install python-pip
sudo pip install redis

# Redis Server
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:rwky/redis
sudo apt-get update
sudo apt-get install redis-server
```

**Note:** `python-software-properties` allows the command `add-apt-repository` to be executed.

###Datatypes

Though, similar to [Memcached](http://memcached.org/), in addition the the simple key-value store, [Redis](http://redis.io/) has the following datatypes:

  - [strings](http://redis.io/topics/data-types#strings)
  - [lists](http://redis.io/topics/data-types#lists)
  - [sets](http://redis.io/topics/data-types#sets)
  - [hashes](http://redis.io/topics/data-types#hashes)
  - [sorted sets](http://redis.io/topics/data-types#sorted-sets)
  - [bitmaps and hyperloglogs](http://redis.io/topics/data-types#bitmaps-and-hyperloglogs)

###Data Persistence

Another great feature provided by [Redis](http://redis.io/) (not found in [Memcached](http://memcached.org/)), is data persistence.  By default, Redis implements [snapshotting](http://redis.io/topics/persistence#snapshotting) the dataset.  This is defined within [`redis.conf`](https://github.com/antirez/redis/blob/unstable/redis.conf#L170):

```bash
...
save 900 1
save 300 10
save 60 10000
...
```

The first line implies, save the dataset into disk, as `dump.rdb`, after 900 seconds (15 minutes), if there is at least 1 change to the dataset.  This allows `dump.rdb` to be loaded into memory, at each redis server start-up.

Alternatively, [Redis](http://redis.io/) has the capacity to store redis commands to an AOF file, or [Append Only File](http://redis.io/topics/persistence#append-only-file).  When the redis server boots, the AOF file reruns previous redis commands, which restores the previous dataset state.

**Note:** the term *dataset* refers to the full redis data stored in memory.

###Autostarting

Since implementing [Redis](http://redis.io/) entails both the redis-server, and the redis-py client, it is important to ensure the server is running when attempting to perform an operation (from the client).  Luckily, the above [installation](https://github.com/jeff1evesque/machine-learning/wiki/Redis#installation-on-ubuntu) technique, defines the `/etc/init/redis-server.conf`.  Essentially, this file tells Ubuntu's [Upstart](http://upstart.ubuntu.com/), to start redis when the Ubuntu machine boots-up.

However, it is important the following line from `/etc/init/redis-server.override` is commented out:

```bash
#manual
```

Otherwise, the autostart feature will be overridden, and will require manual start.  Trivially, if autostart is not preferred, simply uncomment the above line from `/etc/init/redis-server.override`, or comment out the contents of `redis-server.conf`, more specifically, the `exec` command:

```bash
#exec start-stop-daemon --start --chuid redis:redis --pidfile /var/run/redis/redis.pid --umask 007 --exec /usr/bin/redis-server -- /etc/redis/redis.conf
```

**Note:** the `/etc/init/` directory contains configuration files used by [Upstart](http://upstart.ubuntu.com/).  The contained files tells Upstart how and when to start, stop, reload the configuration, or query the status of a service.

**Note:** Older versions of Ubuntu loaded startup scripts from `/etc/init.d/` via sysvinit.  More recent versions of Ubuntu have phased our sysvinit with upstart.  However, Ubuntu 15.04 will [replace](https://wiki.ubuntu.com/systemd#Warning.21_Experimental_code) upstart with `systemd`.

###Server Commands

Whether or not the redis-server autostarts, the following are commands to start, restart, and stop the redis-server:

```bash
sudo start redis-server
sudo restart redis-server
sudo stop redis-server
```

###Client Commands

The redis-py [client API](https://redis-py.readthedocs.org/en/latest/) is straightforward.  An example implementation can be seen within [`redis_query.py`](https://github.com/jeff1evesque/machine-learning/blob/master/brain/cache/redis_query.py).  Though, the latter example, is a client interface with just a subset of all redis-py [client commands](https://redis-py.readthedocs.org/en/latest/).

###Connection Pools

A redis [connection pool](https://pypi.a.ssl.fastly.net/pypi/redis/2.9.1#connection-pools), manages a set of connection instances. By default, the maximum limit is 10,000 concurrent connections, and can be adjusted within [`redis.conf`](https://github.com/antirez/redis/blob/unstable/redis.conf), in the [`maxmemory`](https://github.com/antirez/redis/blob/unstable/redis.conf#L478-L499) directive.

The following implementation defines a reusable [connection pool](https://pypi.a.ssl.fastly.net/pypi/redis/2.9.1#connection-pools), based on the supplied host, port, and (redis) database number (0-15):

```bash
pool        = redis.ConnectionPool(host=self.host, port=self.port, db=self.db_num)
self.server = redis.StrictRedis(connection_pool=pool)
```

This allows the redis client, `redis.StrictRedis`, to reuse a previous [connection](https://pypi.a.ssl.fastly.net/pypi/redis/2.9.1#connections) within the pool, which may be idle from pervious use.  This saves a considerable load, since a new connection does not need to be made for a given query, when the client reuses a previous connection.

**Note:** The number of redis databases available, can be configured within [`redis.conf`](https://github.com/antirez/redis/blob/unstable/redis.conf#L146), by changing the `database` value.  By default, it is set to 16.