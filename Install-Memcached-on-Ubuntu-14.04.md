- First, update and  upgrade your server

	`apt-get update && apt-get upgrade -y`

- Then, install memcached service

	`apt-get install memcached -y`

- Now, you have to modify a couple of parameters. Feel free to set this up as you wish.

		# Amount of memory that memcached daemon will use
		-m 700

		# Set ip address
		-l X.X.X.X

		# Port to listen
		-p 11211

- Finally, restart the service
	
	`service memcached restart`

- To check if memcached is up and running

	`echo stats | nc 127.0.0.1 11211`

	you should see and output like this

	```	
	STAT pid 13308
	STAT uptime 372
	STAT time 1421166522
	STAT version 1.4.14 (Ubuntu)
	STAT libevent 2.0.21-stable
	STAT pointer_size 64
	STAT rusage_user 0.015533
	STAT rusage_system 0.011932
	STAT curr_connections 5
	STAT total_connections 9
	STAT connection_structures 6
	STAT reserved_fds 20
	STAT cmd_get 0
	STAT cmd_set 0
	STAT cmd_flush 0
	STAT cmd_touch 0
	STAT get_hits 0
	STAT get_misses 0
	STAT delete_misses 0
	STAT delete_hits 0
	STAT incr_misses 0
	STAT incr_hits 0
	STAT decr_misses 0
	STAT decr_hits 0
	STAT cas_misses 0
	STAT cas_hits 0
	STAT cas_badval 0
	STAT touch_hits 0
	STAT touch_misses 0
	STAT auth_cmds 0
	STAT auth_errors 0
	STAT bytes_read 133
	STAT bytes_written 3168
	STAT limit_maxbytes 734003200
	STAT accepting_conns 1
	STAT listen_disabled_num 0
	STAT threads 4
	STAT conn_yields 0
	STAT hash_power_level 16
	STAT hash_bytes 524288
	STAT hash_is_expanding 0
	STAT expired_unfetched 0
	STAT evicted_unfetched 0
	STAT bytes 0
	STAT curr_items 0
	STAT total_items 0
	STAT evictions 0
	STAT reclaimed 0
	END
	```
[Apache Solr 4.9.0 on ubuntu 14.04](../Install-Apache-Solr-4.9.0-on-Ubuntu-14.04-Trusty) | [Home](../Home)